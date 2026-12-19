# Add a Valkey semantic cache to an LLM application

Use Valkey Search to cache generated answers by embedding similarity. The
application embeds a question, performs one nearest-neighbor lookup in Valkey,
and calls the LLM only when no cached answer is close enough.

OpenEverest provides the LLM, embedding model, Valkey cache, and connection
Secrets as separate primitives. Application policy—thresholds, cache scope,
privacy, and when an answer is safe to reuse—stays in your application.

:::warning[Correctness trade-off]

A high cache hit rate can include wrong answers. General-purpose embeddings
group questions by topic, but often fail to distinguish direction or negation.
Start with exact matching, measure false hits on representative traffic, and
enable fuzzy reuse only where the application accepts that risk.

:::

## Prerequisites

You need:

- the KServe and Valkey providers installed;
- an OpenAI-compatible LLM endpoint, such as one created by
  [Serve an LLM through the AI Gateway](serve-llm-with-ai-gateway.md);
- an embedding model with known vector dimensions;
- an application that can call the embedding endpoint, Valkey, and the LLM;
- a Redis/Valkey client that can store binary vectors.

This guide uses all-MiniLM-L6-v2, which produces 384-dimensional vectors.

## 1. Create an embedding model

Save this as `minilm.yaml`:

```yaml title="minilm.yaml"
apiVersion: core.openeverest.io/v1alpha1
kind: Instance
metadata:
  name: minilm
  namespace: model-serving
spec:
  providerRef:
    name: provider-kserve
  topology:
    type: predictor
  components:
    predictor:
      type: modelServer
      replicas: 1
      resources:
        limits:
          cpu: "2"
          memory: 4Gi
      parameters:
        modelFormat: huggingface
        storageURI: hf://sentence-transformers/all-MiniLM-L6-v2
        task: text_embedding
```

Apply it and wait for the `Instance`:

```sh
kubectl apply -f minilm.yaml
kubectl -n model-serving get instance minilm -w
```

For the in-cluster endpoint, call the `uri` and `model` values from the
`minilm-conn` Secret. The KServe Hugging Face runtime serves embeddings at:

```text
<uri>/openai/v1/embeddings
```

## 2. Create a Valkey cache

The `valkey-bundle` image includes the search module. Use a separate Valkey
Instance for semantic-cache data; do not share it with AI Gateway rate-limit
counters.

```yaml title="semantic-cache.yaml"
apiVersion: core.openeverest.io/v1alpha1
kind: Instance
metadata:
  name: semantic-cache
  namespace: model-serving
spec:
  providerRef:
    name: valkey
  version: "9.0"
  topology:
    type: replication
  components:
    engine:
      type: valkey
      image: valkey/valkey-bundle:9.0.6
      replicas: 1
      resources:
        requests:
          cpu: "1"
          memory: 2Gi
        limits:
          cpu: "2"
          memory: 4Gi
      storage:
        size: 10Gi
      parameters:
        config:
          loadmodule: /usr/lib/valkey/libsearch.so
          maxmemory: 3gb
          maxmemory-policy: allkeys-lru
```

Apply it:

```sh
kubectl apply -f semantic-cache.yaml
kubectl -n model-serving get instance semantic-cache -w
```

`allkeys-lru` makes entries evictable under memory pressure. Give every answer a
TTL so cached content does not outlive its source data.

## 3. Create the vector index

The cache stores one hash per cached answer. Every hash uses an `sc:` prefix
and contains the question, answer, and binary embedding.

The Valkey connection Secret contains the TLS CA and credentials. Run the
following Job:

```yaml title="create-semantic-cache-index.yaml"
apiVersion: batch/v1
kind: Job
metadata:
  name: create-semantic-cache-index
  namespace: model-serving
spec:
  ttlSecondsAfterFinished: 300
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: valkey-cli
          image: valkey/valkey-bundle:9.0.6
          env:
            - name: HOST
              valueFrom:
                secretKeyRef:
                  name: semantic-cache-conn
                  key: host
            - name: PORT
              valueFrom:
                secretKeyRef:
                  name: semantic-cache-conn
                  key: port
            - name: REDISCLI_AUTH
              valueFrom:
                secretKeyRef:
                  name: semantic-cache-conn
                  key: password
          volumeMounts:
            - name: ca
              mountPath: /connection
              readOnly: true
          command: ["sh", "-ec"]
          args:
            - >-
              valkey-cli -h "$HOST" -p "$PORT" --tls
              --cacert /connection/ca.crt
              FT.CREATE semcache ON HASH PREFIX 1 sc:
              SCHEMA emb VECTOR HNSW 6 TYPE FLOAT32 DIM 384
              DISTANCE_METRIC COSINE
      volumes:
        - name: ca
          secret:
            secretName: semantic-cache-conn
            items:
              - key: ca.crt
                path: ca.crt
```

```sh
kubectl apply -f create-semantic-cache-index.yaml
kubectl wait --for=condition=complete \
  job/create-semantic-cache-index -n model-serving --timeout=5m
kubectl logs job/create-semantic-cache-index -n model-serving
```

Expected output:

```text
OK
```

Change `DIM 384` when the embedding model changes.

## 4. Implement the cache check

Before calling the LLM:

1. Normalize the question for exact-match storage.
2. Request its embedding from the embedding model.
3. Encode the embedding as 32-bit little-endian floats.
4. Search Valkey for the nearest stored vector.
5. Reuse the answer only when its cosine distance is below the configured
   threshold.
6. On a miss, generate the answer and store it with a TTL.

The equivalent search is:

```text
FT.SEARCH semcache "*=>[KNN 1 @emb $v AS dist]"
  PARAMS 2 v <binary-float32-vector>
  RETURN 2 a dist
  DIALECT 2
```

The equivalent write is:

```text
HSET sc:<id> q "<question>" a "<answer>" emb <binary-float32-vector>
EXPIRE sc:<id> 86400
```

The following Python fragment shows the storage and request policy. Use your
platform's Redis client, TLS configuration, and embedding HTTP client to fill
in connection setup:

```python
import hashlib
import struct


def encode_embedding(values):
    return struct.pack("<" + "f" * len(values), *values)


def lookup(redis, vector):
    results = redis.execute_command(
        "FT.SEARCH",
        "semcache",
        "*=>[KNN 1 @emb $v AS dist]",
        "PARAMS",
        2,
        "v",
        vector,
        "RETURN",
        2,
        "a",
        "dist",
        "DIALECT",
        2,
    )
    return results


def store(redis, question, answer, embedding, ttl_seconds=86400):
    key_id = hashlib.sha256(question.encode()).hexdigest()
    redis.hset(
        f"sc:{key_id}",
        mapping={
            "q": question,
            "a": answer,
            "emb": encode_embedding(embedding),
        },
    )
    redis.expire(f"sc:{key_id}", ttl_seconds)
```

Keep the exact question in the value as well as the vector. That lets you audit
which cached question supplied an answer, and makes it possible to reject
known-risky pairs before serving a semantic hit.

## 5. Choose and evaluate a threshold

Cosine distance is `0` for identical vectors and `2` for opposite vectors.
Choose a threshold from your own labeled examples:

- record exact repeats separately from semantic rewordings;
- include near-misses with the same topic but a different intent;
- count wrong answers, not only hit rate;
- retest after changing the embedding model;
- test negation and directional words such as "enable" and "disable";
- split thresholds or disable fuzzy reuse for safety-sensitive request classes.

Use exact-match caching first. Normalizing case, whitespace, and punctuation
captures repeated prompts without the semantic false-hit risk.

## 6. Monitor the cache

Track at least:

- exact-hit, semantic-hit, miss, and expired-entry counts;
- wrong-answer labels from sampled responses;
- embedding latency and Valkey search latency;
- Valkey memory, evictions, and entry count;
- LLM token usage saved by cache hits.

Set alerts on memory eviction if the cache loses entries faster than expected.
The embedding call normally dominates cache-hit latency; scale the embedding
model rather than Valkey when searches are already sub-millisecond.

## Next steps

- [Serve an LLM through the AI Gateway](serve-llm-with-ai-gateway.md)
- [Create a replicated Valkey instance](../valkey/create-replication-instance.md)
- [Connect to an instance](../general/connect-to-instance.md)
- [Semantic cache reference experiment](https://solanica.io/blog/semantic-cache-llm-valkey-kubernetes/)
