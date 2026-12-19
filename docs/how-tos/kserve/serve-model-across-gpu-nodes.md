# Serve a model across GPU nodes

Use pipeline parallelism when one copy of a model is too large for the GPUs on a
single node. Clients still call one OpenAI model name; KServe and
LeaderWorkerSet place pieces of the model on a head Pod and one or more worker
Pods.

This changes the placement of one model copy. It is not the same as
`replicas`, which creates additional complete copies for more traffic.

## Prerequisites

You need:

- the KServe provider;
- LeaderWorkerSet, either installed by the provider or managed by the platform;
- enough GPUs for the head and every worker in each replica;
- a working GPU device plugin on every GPU node;
- pod-to-pod networking between all members of the model group.

Enable LeaderWorkerSet in the KServe provider:

```yaml title="provider-values.yaml"
lws:
  enabled: true
```

```sh
helm upgrade --install provider-kserve \
  oci://ghcr.io/openeverest/charts/provider-kserve \
  --namespace everest-system \
  -f provider-values.yaml
```

If LeaderWorkerSet was installed after the LLM controller started, restart the
controller so it observes the new CRD:

```sh
kubectl -n everest-system rollout restart \
  deployment/kserve-llmisvc-controller-manager
```

## 1. Choose the parallelism

| Setting | Meaning | Use it when |
| --- | --- | --- |
| `tensorParallelSize` | Splits a model across GPUs in one Pod and node | The model fits on one multi-GPU server. |
| `workerCount` and `pipelineParallelSize` | Splits a model across nodes | One server cannot hold the model. |
| `replicas` or autoscaling min/max | Creates complete copies of the selected layout | You need more request capacity. |

For pipeline parallelism:

- `workerCount` is the number of worker Pods in addition to the head;
- `pipelineParallelSize` must equal `workerCount + 1`;
- the requested GPU count on each head and worker must be at least
  `tensorParallelSize`.

`pipelineParallelSize` alone only adds a vLLM flag. It does not create workers.

## 2. Create a two-node model

The following model runs one GPU on the head and one GPU on a worker. Replace
the model and resource sizes for your hardware:

```yaml title="qwen-two-node.yaml"
apiVersion: core.openeverest.io/v1alpha1
kind: Instance
metadata:
  name: qwen-two-node
  namespace: model-serving
spec:
  providerRef:
    name: provider-kserve
  topology:
    type: llm
    parameters:
      externalAccess: EnvoyAIGateway
  components:
    llmEngine:
      type: vllm
      replicas: 1
      resources:
        requests:
          cpu: "3"
          memory: 16Gi
        limits:
          memory: 16Gi
      parameters:
        modelURI: hf://Qwen/Qwen2.5-7B-Instruct
        modelName: qwen2.5-7b-instruct
        gpuCount: 1
        tensorParallelSize: 1
        pipelineParallelSize: 2
        workerCount: 1
```

If the workers need different CPU, memory, or GPU resources, set
`workerResources`. Unset fields are copied from the head resources:

```yaml
workerResources:
  requests:
    cpu: "3"
    memory: 16Gi
  limits:
    memory: 16Gi
    nvidia.com/gpu: "1"
```

Apply the Instance:

```sh
kubectl apply -f qwen-two-node.yaml
kubectl -n model-serving get instance qwen-two-node -w
```

## 3. Verify the worker group

List the Pods with their nodes:

```sh
kubectl -n model-serving get pods -o wide | grep qwen-two-node
```

A two-stage group should contain one head and one worker:

```text
qwen-two-node-kserve-mn-0       Running   ...   gpu-node-a
qwen-two-node-kserve-mn-0-1     Running   ...   gpu-node-b
```

Check the generated KServe resource and the leader group:

```sh
kubectl -n model-serving get llminferenceservice qwen-two-node -o yaml
kubectl -n model-serving get leaderworkerset
```

The head serves the client API and coordinates the pipeline. Worker startup and
model loading can take several minutes.

## 4. Call the logical model

The client does not know which Pod owns which layer. Read the same connection
Secret used for a single-node model:

```sh
uri="$(kubectl -n model-serving get secret qwen-two-node-conn \
  -o jsonpath='{.data.uri}' | base64 -d)"
key="$(kubectl -n model-serving get secret qwen-two-node-conn \
  -o jsonpath='{.data.password}' | base64 -d)"
model="$(kubectl -n model-serving get secret qwen-two-node-conn \
  -o jsonpath='{.data.model}' | base64 -d)"

curl "$uri/chat/completions" \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $key" \
  -d "{\"model\":\"$model\",\"messages\":[{\"role\":\"user\",\"content\":\"Hello\"}]}"
```

## 5. Size one full replica

One replica means the entire group:

```text
replicas: 1
  = 1 head + workerCount workers
```

For `replicas: 2`, the provider needs enough capacity for two complete rings:
two heads and two copies of every worker. Do not scale replicas to spread one
model across nodes.

Also account for model downloads. Every Pod in the ring downloads the full
model before loading its assigned layers. Raise
`storageInitializer.resources.limits.memory`, or use a `pvc://` or OCI model
URI where that better fits the environment.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `pipelineParallelSize` is rejected | Set it to `workerCount + 1`. |
| No worker Pod exists | Set `workerCount`; `pipelineParallelSize` alone is flag-only. |
| Worker GPU request is rejected | Set the merged head or worker GPU count to at least `tensorParallelSize`. |
| Workers never join | Verify pod networking, port 29501, and the NCCL ports; inspect controller and vLLM logs. |
| `ConfigNotFound` names a pipeline preset | Keep `llmPresets.enabled=true` in the provider chart. |
| One Pod restarts and all Pods are recreated | This is LeaderWorkerSet's group behavior for one model copy. |

## Next steps

- [Serve an LLM through the AI Gateway](serve-llm-with-ai-gateway.md)
- [Add a Valkey semantic cache](add-semantic-cache.md)
- [KServe multi-node reference](https://github.com/openeverest/provider-kserve/blob/main/docs/llm-multi-node.md)
