# Serve an LLM through the AI Gateway

Deploy a vLLM model as an OpenEverest `Instance`, expose it on one shared
OpenAI-compatible HTTPS endpoint, and protect it with a per-model API key and
optional token quota.

The result is:

```text
https://llm.example.com/v1
Authorization: Bearer <model-key>
{"model":"<model-name>","messages":[...]}
```

:::warning[Alpha]

The KServe provider is alpha, and OpenEverest 2.0.0-rc.1 is a release
candidate, not intended for production. Select a provider release that is
compatible with the installed OpenEverest release. The provider's
preflight checks report incompatible combinations before Helm changes the
cluster.

:::

## Prerequisites

You need:

- Kubernetes in the range supported by the selected provider release;
- a compatible OpenEverest installation;
- Helm 3 and `kubectl`;
- GPU nodes advertised as `nvidia.com/gpu`;
- a `LoadBalancer` implementation with a publicly reachable address;
- a hostname that resolves to the gateway address, or `nip.io` for a test;
- outbound access to pull the vLLM image and download the model;
- cert-manager with Gateway API support.

Verify that Kubernetes sees the GPUs:

```sh
kubectl get nodes \
  -o custom-columns=NAME:.metadata.name,GPU:.status.allocatable.nvidia\\.com/gpu
```

## 1. Install Gateway API and cert-manager

cert-manager must start after the Gateway API custom resources exist. Install
the CRDs from the Envoy Gateway version pinned by the provider, then install
cert-manager with Gateway API support enabled:

```sh
helm pull oci://docker.io/envoyproxy/gateway-helm \
  --version v1.9.2 --untar -d /tmp/eg
kubectl apply --server-side \
  -f /tmp/eg/gateway-helm/charts/crds/crds/gatewayapi-crds.yaml

helm repo add jetstack https://charts.jetstack.io
helm repo update
helm upgrade --install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --version v1.16.2 \
  --set crds.enabled=true \
  --set config.apiVersion=controller.config.cert-manager.io/v1alpha1 \
  --set config.kind=ControllerConfiguration \
  --set config.enableGatewayAPI=true \
  --wait
```

If cert-manager was already running, upgrade it with the same Gateway API
setting and restart its Deployment after the CRDs are present:

```sh
kubectl -n cert-manager rollout restart deployment/cert-manager
```

Check the provider's compatibility matrix before using different dependency
versions.

## 2. Install the KServe provider and AI Gateway

Create `provider-values.yaml`:

```yaml title="provider-values.yaml"
envoy-gateway:
  enabled: true
envoy-ai-gateway:
  enabled: true
aiGateway:
  enabled: true
  gatewayService:
    type: LoadBalancer
storageInitializer:
  resources:
    limits:
      cpu: "2"
      memory: 4Gi
```

Set `envoy-gateway.enabled` or `envoy-ai-gateway.enabled` to `false` if your
platform already owns that dependency. Do not run two Envoy Gateway controllers
against the same `Gateway` resources.

For the first install, temporarily allow HTTP so you can discover the gateway
address before TLS and DNS are configured:

```sh
helm install provider-kserve \
  oci://ghcr.io/openeverest/charts/provider-kserve \
  --namespace openeverest-system \
  -f provider-values.yaml \
  --set aiGateway.auth.allowInsecureHTTP=true
```

Wait for the provider to register and read the public address:

```sh
kubectl get provider kserve
kubectl -n openeverest-system get gateway provider-kserve-ai-gateway
kubectl -n openeverest-system get gateway provider-kserve-ai-gateway \
  -o jsonpath='{.status.addresses[0].value}{"\n"}'
```

For a public DNS name, create an `A` record for the gateway address. For a test,
use `<address-with-dashes>.nip.io`.

## 3. Enable HTTPS

API keys must use HTTPS. In the example, cert-manager obtains a Let's Encrypt
certificate through the gateway's HTTP-01 listener.

Save this as `ai-gateway-issuer.yaml` and replace the namespace in
`parentRefs` if the provider release uses a different namespace:

```yaml title="ai-gateway-issuer.yaml"
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod-ai-gateway
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-prod-ai-gateway-account
    solvers:
      - http01:
          gatewayHTTPRoute:
            parentRefs:
              - name: provider-kserve-ai-gateway
                namespace: openeverest-system
                kind: Gateway
                sectionName: acme-http01
```

```sh
kubectl apply -f ai-gateway-issuer.yaml
```

Add TLS to `provider-values.yaml`:

```yaml
aiGateway:
  enabled: true
  gatewayService:
    type: LoadBalancer
  tls:
    enabled: true
    hostname: llm.example.com
    acmeHTTP01: true
    issuerRef:
      name: letsencrypt-prod-ai-gateway
      kind: ClusterIssuer
```

Upgrade without `allowInsecureHTTP`:

```sh
helm upgrade provider-kserve \
  oci://ghcr.io/openeverest/charts/provider-kserve \
  --namespace openeverest-system \
  -f provider-values.yaml

kubectl -n openeverest-system wait \
  certificate/provider-kserve-ai-gateway-tls \
  --for=condition=Ready --timeout=10m
```

Any HTTP status from this request confirms that the HTTPS endpoint is live. It
returns `404` until the first model is deployed, and `401` without a key after
that:

```sh
curl -s -o /dev/null -w '%{http_code}\n' \
  https://llm.example.com/v1/models
```

Use DNS-01 instead of HTTP-01 when port 80 is not publicly reachable or when you
need a wildcard certificate.

## 4. Create the LLM Instance

Create `qwen-small.yaml`:

```yaml title="qwen-small.yaml"
apiVersion: core.openeverest.io/v1
kind: Instance
metadata:
  name: qwen-small
  namespace: model-serving
spec:
  providerRef:
    name: kserve
  topology:
    type: llm
    parameters:
      externalAccess: EnvoyAIGateway
      tokenLimitPerHour: 3000
  components:
    llmEngine:
      type: vllm
      replicas: 1
      resources:
        requests:
          cpu: "3"
          memory: 12Gi
        limits:
          memory: 12Gi
      parameters:
        modelURI: hf://Qwen/Qwen3-0.6B
        modelName: qwen3-0.6b
        gpuCount: 1
        tensorParallelSize: 1
```

Create the namespace and apply the Instance:

```sh
kubectl create namespace model-serving
kubectl apply -f qwen-small.yaml
kubectl -n model-serving get instance qwen-small -w
```

The first start can take several minutes while the runtime image and model are
downloaded. The provider translates the `Instance` into a KServe
`LLMInferenceService`, KServe creates the workload, and the provider registers
the model on the shared gateway.

Choose `modelName` carefully. It identifies the model in OpenAI requests and
must be unique across the gateway.

## 5. Read the connection details

The provider writes the endpoint, API key, key identifier, and model name to the
`<instance>-conn` Secret:

| Key | Content |
| --- | --- |
| `uri` | OpenAI-compatible base URL ending in `/v1` |
| `password` | Per-model API key |
| `username` | Non-secret key identifier used in metrics |
| `model` | Value to send in the OpenAI `model` field |

```sh
secret() {
  kubectl -n model-serving get secret qwen-small-conn \
    -o jsonpath="{.data.$1}" | base64 -d
}

curl "$(secret uri)/chat/completions" \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $(secret password)" \
  --data "$(cat <<JSON
{"model":"$(secret model)","messages":[{"role":"user","content":"Explain Kubernetes in one sentence."}]}
JSON
)"
```

The same endpoint works with an OpenAI SDK:

```python
from openai import OpenAI

client = OpenAI(base_url="<uri>", api_key="<password>")
response = client.chat.completions.create(
    model="<model>",
    messages=[{"role": "user", "content": "Hello"}],
)
print(response.choices[0].message.content)
```

Anthropic-style clients can send the same key in the `x-api-key` header.

## 6. Add token quotas

`tokenLimitPerHour` is accepted without a rate-limit backend, but enforcement
requires a Redis-compatible store. Use a dedicated Valkey instance with TLS
disabled for the gateway rate-limit service:

```yaml
envoy-gateway:
  config:
    envoyGateway:
      rateLimit:
        backend:
          type: Redis
          redis:
            url: valkey-vk-quota-primary.model-serving.svc.cluster.local:6379
```

When the backend requires a password, put it in a Secret in the provider
namespace and add it to the Envoy Gateway rate-limit Deployment as
`REDIS_AUTH`. Add the block to `provider-values.yaml`, upgrade the
release, and restart `envoy-gateway`:

```sh
helm upgrade provider-kserve \
  oci://ghcr.io/openeverest/charts/provider-kserve \
  --namespace openeverest-system \
  -f provider-values.yaml
kubectl -n openeverest-system rollout restart deployment/envoy-gateway
```

Keep quota counters and semantic-cache data separate. Quota counters must not be
evicted, while a semantic cache intentionally uses eviction under memory
pressure.

## 7. Operate the model

- **Rotate the key:** delete
  `<instance>-ai-gateway-key` in the Instance namespace. The provider creates a
  replacement and updates the connection details.
- **Add another model:** create another Instance on the same gateway. Give it a
  unique `modelName` and it receives a separate key.
- **Remove access:** switch `externalAccess` away from `EnvoyAIGateway`, or
  delete the Instance.
- **Investigate `403`:** the key is valid but belongs to a different model.
- **Investigate `429`:** the key and model exhausted their hourly token quota.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Certificate is not Ready | Confirm DNS resolves to the gateway address, port 80 is reachable, and the ACME challenge exists. |
| Model Pod is `Init:OOMKilled` | Raise `storageInitializer.resources.limits.memory`; multi-GB model downloads can exceed the default. |
| Model is stuck after an update | A GPU rollout can retain the old Pod to avoid a surge. Check events and the new Pod's GPU request. |
| Model name is rejected | Another Instance already serves that `modelName` on the shared gateway. |
| `401` is returned | The key is missing, unknown, or rotated. Read the latest `<instance>-conn` Secret. |

## Next steps

- [Serve a model across GPU nodes](serve-model-across-gpu-nodes.md)
- [Add a Valkey semantic cache](add-semantic-cache.md)
- [Connect to an instance](../general/connect-to-instance.md)
- [KServe Provider documentation](https://github.com/openeverest/provider-kserve/tree/main/docs)
