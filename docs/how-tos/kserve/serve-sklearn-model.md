# Serve an sklearn model with KServe

Deploy a CPU-only sklearn predictor, verify the OpenEverest `Instance`, and
send a real inference request to the model endpoint.

This guide uses a small public Iris model from the KServe examples. It is useful
for validating the complete serving path without requiring a GPU or a large
model download.

## Prerequisites

You need:

- a Kubernetes cluster in the provider's supported version range;
- a compatible OpenEverest installation in `openeverest-system` (an installation upgraded from OpenEverest 1.x runs in `everest-system`: use that namespace in the commands below);
- Helm 3 and `kubectl` configured for the cluster;
- cert-manager, which KServe requires for admission-webhook certificates;
- outbound access to the model artifact and serving-runtime image.

Install cert-manager if it is not already present:

```sh
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true
```

## 1. Install the provider

Install the KServe provider. The chart also installs the KServe CRDs,
controllers, serving runtimes, and storage-container support:

```sh
helm install provider-kserve \
  oci://ghcr.io/openeverest/charts/provider-kserve \
  --namespace openeverest-system
```

Keep the provider's preflight checks enabled. They reject unsupported
Kubernetes or dependency combinations before the chart changes the cluster.

Verify that the provider registered and the sklearn serving runtime exists:

```sh
kubectl get provider kserve
kubectl get clusterservingruntime kserve-sklearnserver
```

The provider also appears as **Installed** in the Plugin Hub:

![KServe provider installed from the Plugin Hub](../../images/v2-kserve-provider-installed.png)

## 2. Create the namespace

```sh
kubectl create namespace kserve-demo
```

## 3. Create the Instance

Save this as `sklearn-iris.yaml`:

```yaml title="sklearn-iris.yaml"
apiVersion: core.openeverest.io/v1
kind: Instance
metadata:
  name: sklearn-iris
  namespace: kserve-demo
spec:
  providerRef:
    name: kserve
  topology:
    type: predictor
  components:
    predictor:
      type: modelServer
      replicas: 1
      resources:
        requests:
          cpu: "1"
          memory: 2Gi
        limits:
          cpu: "1"
          memory: 2Gi
      parameters:
        modelFormat: sklearn
        storageURI: gs://kfserving-examples/models/sklearn/1.0/model
        minReplicas: 1
        maxReplicas: 3
```

Apply it:

```sh
kubectl apply -f sklearn-iris.yaml
```

The provider translates the `predictor` topology into a KServe
`InferenceService`. KServe selects the runtime that matches `modelFormat`,
downloads the model from `storageURI`, and creates a stable in-cluster service.

The `minReplicas` value must be at least one because KServe runs in Standard
mode. The provider can autoscale above that floor up to `maxReplicas`.

## 4. Verify the predictor

Watch the OpenEverest status:

```sh
kubectl get instances -n kserve-demo -w
```

Expected final state:

```text
NAME           PROVIDER   AVAILABLE   STATUS   AGE
sklearn-iris   kserve     True        Ready    1m
```

Verify the KServe resource and model-server workload:

```sh
kubectl get inferenceservice sklearn-iris -n kserve-demo
kubectl get pods -n kserve-demo
kubectl get svc sklearn-iris-predictor -n kserve-demo
```

The UI reports the same result on the **Instances** page:

![A ready sklearn predictor in OpenEverest](../../images/v2-kserve-instance-ready.png)

If the status remains `Creating` or `ApplyingChanges`, inspect the instance,
KServe resource, and provider logs:

```sh
kubectl describe instance sklearn-iris -n kserve-demo
kubectl describe inferenceservice sklearn-iris -n kserve-demo
kubectl logs -n openeverest-system \
  deployment/provider-kserve
```

## 5. Send an inference request

OpenEverest writes non-secret endpoint details to `sklearn-iris-conn`. This
predictor publishes `uri` and `model` keys but does not require an API key for
the in-cluster endpoint.

Save this as `verify-sklearn-iris.yaml`:

```yaml title="verify-sklearn-iris.yaml"
apiVersion: batch/v1
kind: Job
metadata:
  name: verify-sklearn-iris
  namespace: kserve-demo
spec:
  ttlSecondsAfterFinished: 300
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: curl
          image: curlimages/curl:8.24.0
          env:
            - name: URI
              valueFrom:
                secretKeyRef:
                  name: sklearn-iris-conn
                  key: uri
            - name: MODEL
              valueFrom:
                secretKeyRef:
                  name: sklearn-iris-conn
                  key: model
          command: ["sh", "-ec"]
          args:
            - >-
              exec curl --fail --silent --show-error
              -H 'Content-Type: application/json'
              --data '{"instances":[[5.1,3.5,1.4,0.2]]}'
              "$URI/v1/models/$MODEL:predict"
```

Run it:

```sh
kubectl apply -f verify-sklearn-iris.yaml
kubectl wait --for=condition=complete \
  job/verify-sklearn-iris -n kserve-demo --timeout=5m
kubectl logs job/verify-sklearn-iris -n kserve-demo
```

Expected output:

```json
{"predictions":[0]}
```

The response classifies the sample input with the Iris model. Other KServe
runtimes can use a different inference protocol, so construct application
requests for the selected runtime rather than assuming every model accepts the
KServe v1 request above.

## Secure or expose the endpoint

The example endpoint is reachable only inside the Kubernetes cluster. Before
exposing a model, add the provider's supported gateway, ingress, TLS, and
authentication controls, and protect model or inference data according to
your requirements. Do not expose the model server directly without access
control.

## Next steps

- [Connect to an instance](../general/connect-to-instance.md)
- [KServe Provider](../../extend/providers.md)
- [TLS](../../security/tls_setup.md)
