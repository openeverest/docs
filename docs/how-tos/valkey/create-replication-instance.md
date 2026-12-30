# Create a replicated Valkey instance

Create a persistent Valkey primary with one replica, verify the roles, and
connect over TLS without placing credentials in the client command line.

This guide uses the community Valkey Operator provider as a concrete example.
The OpenEverest `Instance` and connection-Secret workflow remains
provider-independent.

## Prerequisites

You need:

- a Kubernetes cluster with a default StorageClass;
- a compatible OpenEverest installation in `openeverest-system` (an installation upgraded from OpenEverest 1.x runs in `everest-system`: use that namespace in the commands below);
- Helm 3 and `kubectl` configured for the cluster.

The provider can generate an instance CA without cert-manager. Install
cert-manager separately only when the `Instance` uses a cert-manager issuer.

## 1. Install the provider

Install the Valkey provider and its bundled operator:

```sh
helm install provider-valkey \
  oci://ghcr.io/openeverest/charts/provider-valkey \
  --namespace openeverest-system
```

Verify that the provider and development preset are available:

```sh
kubectl get provider valkey
kubectl get clusterinstancepreset valkey-dev
```

The provider also appears as **Installed** in the Plugin Hub:

![Valkey provider installed from the Plugin Hub](../../images/v2-valkey-provider-installed.png)

## 2. Create the namespace

```sh
kubectl create namespace valkey-demo
```

## 3. Create the Instance

Save this as `cache-db.yaml`:

```yaml title="cache-db.yaml"
apiVersion: core.openeverest.io/v1
kind: Instance
metadata:
  name: cache-db
  namespace: valkey-demo
spec:
  providerRef:
    name: valkey
  topology:
    type: replication
  deletionPolicy: Cascade
  components:
    engine:
      type: valkey
      replicas: 1
      resources:
        requests:
          cpu: 500m
          memory: 1Gi
        limits:
          cpu: "1"
          memory: 2Gi
      storage:
        size: 5Gi
```

Apply it:

```sh
kubectl apply -f cache-db.yaml
```

In the `replication` topology, `replicas: 1` means one primary plus one
replica. Set it to zero for a primary-only deployment, or increase it when
the availability requirements justify additional replicas.

TLS is enabled by default. The provider creates an instance CA and publishes
the CA and client material in the connection Secret.

## 4. Verify the deployment

Watch the OpenEverest status:

```sh
kubectl get instances -n valkey-demo -w
```

Expected final state:

```text
NAME       PROVIDER   AVAILABLE   STATUS   AGE
cache-db   valkey     True        Ready    1m
```

Verify that the operator created one primary and one replica:

```sh
kubectl get valkeycluster,valkeynode -n valkey-demo
kubectl get pods -n valkey-demo
kubectl get svc valkey-cache-db-primary -n valkey-demo
```

The UI reports the same result on the **Instances** page:

![A ready replicated Valkey instance in OpenEverest](../../images/v2-valkey-instance-ready.png)

If a pod is initially unschedulable while its PersistentVolumeClaim is
provisioning, wait for the StorageClass provisioner to bind the volume and
check the events again:

```sh
kubectl get pvc -n valkey-demo
kubectl get events -n valkey-demo --sort-by=.lastTimestamp
```

If the status still does not become Ready, inspect the instance and provider:

```sh
kubectl describe instance cache-db -n valkey-demo
kubectl logs -n openeverest-system deployment/provider-valkey
```

## 5. Write, read, and verify the primary

OpenEverest writes `cache-db-conn`. Use its `host`, `port`, `password`, and
`ca.crt` keys for the client. Set `REDISCLI_AUTH` so the password is not
included in the process arguments.

Save this as `verify-cache-db.yaml`:

```yaml title="verify-cache-db.yaml"
apiVersion: batch/v1
kind: Job
metadata:
  name: verify-cache-db
  namespace: valkey-demo
spec:
  ttlSecondsAfterFinished: 300
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: valkey-cli
          image: valkey/valkey:9
          env:
            - name: HOST
              valueFrom:
                secretKeyRef:
                  name: cache-db-conn
                  key: host
            - name: PORT
              valueFrom:
                secretKeyRef:
                  name: cache-db-conn
                  key: port
            - name: REDISCLI_AUTH
              valueFrom:
                secretKeyRef:
                  name: cache-db-conn
                  key: password
          volumeMounts:
            - name: connection-ca
              mountPath: /connection
              readOnly: true
          command: ["sh", "-ec"]
          args:
            - >-
              valkey-cli -h "$HOST" -p "$PORT" --tls
              --cacert /connection/ca.crt SET howto:status ready;
              valkey-cli -h "$HOST" -p "$PORT" --tls
              --cacert /connection/ca.crt GET howto:status;
              valkey-cli -h "$HOST" -p "$PORT" --tls
              --cacert /connection/ca.crt --raw ROLE | head -1
      volumes:
        - name: connection-ca
          secret:
            secretName: cache-db-conn
            items:
              - key: ca.crt
                path: ca.crt
```

Run it:

```sh
kubectl apply -f verify-cache-db.yaml
kubectl wait --for=condition=complete \
  job/verify-cache-db -n valkey-demo --timeout=5m
kubectl logs job/verify-cache-db -n valkey-demo
```

Expected output:

```text
OK
ready
master
```

The final line confirms that the primary service routed the command to the
current primary. Read replicas can serve reads only; applications must handle
the topology's primary and failover behavior.

## When to use the cluster topology

Use `cluster` when the data or write volume needs partitioning across at least
three shards. It requires a cluster-aware client and changes how clients discover
nodes and follow hash-slot redirections. Inspect the installed provider's
schema before switching:

```sh
kubectl get provider valkey \
  -o jsonpath='{.spec.topologies.cluster}'
```

Do not move to the cluster topology only to add redundancy. Replication
provides a simpler high-availability path when one shard is sufficient.

## Next steps

- [Connect to an instance](../general/connect-to-instance.md)
- [TLS for database instances](../../security/database_tls.md)
- [Monitoring](../../use/monitoring.md)
- [Change and delete instances](../../use/manage_instances.md)
