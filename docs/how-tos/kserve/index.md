# KServe how-tos

These guides cover model-serving workflows with KServe. The
OpenEverest `Instance` and connection-Secret contracts are shared across
providers, while the model source, serving runtime, compute profile, and
inference API are specific to the selected topology.

Use the `predictor` topology for predictive and embedding models served by a
KServe runtime. Use the `llm` topology for vLLM-based generative models. The
`llm` topology adds model size, GPU or CPU profile, context, KV-cache, and
parallelism choices that are not relevant to a conventional predictor.

KServe models are downloaded from the storage URI you provide. Plan for
registry or object-store credentials, model licenses, outbound network access,
and sufficient CPU, memory, or GPU capacity before deployment.

## Start here

- [Serve an LLM through the AI Gateway](serve-llm-with-ai-gateway.md)
- [Serve a model across GPU nodes](serve-model-across-gpu-nodes.md)
- [Add a Valkey semantic cache](add-semantic-cache.md)
- [Serve an sklearn model](serve-sklearn-model.md)
