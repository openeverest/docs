# Create a standalone ClickHouse instance

Create one persistent ClickHouse server, verify the OpenEverest `Instance`, and
run a write/read query through the generated HTTP endpoint.

This guide uses the Altinity ClickHouse provider as a concrete example. A
standalone deployment is the smallest topology and is useful for learning the
workflow or validating workloads before adding replication and Keeper.

## Prerequisites

You need:

- a Kubernetes cluster with a default StorageClass;
- a compatible OpenEverest installation in `openeverest-system` (an installation upgraded from OpenEverest 1.x runs in `everest-system`: use that namespace in the commands below);
- Helm 3 and `kubectl` configured for the cluster.

Install cert-manager before the provider only if you plan to enable
cert-manager-issued TLS certificates. See
[TLS](../../security/tls_setup.md).

## 1. Install the provider

Install the Altinity ClickHouse provider and its bundled operator:

```sh
helm install provider-altinity-clickhouse \
  oci://ghcr.io/openeverest/charts/provider-altinity-clickhouse \
  --namespace openeverest-system
```

Verify that the provider and standalone preset are available:

```sh
kubectl get provider altinity-clickhouse
kubectl get clusterinstancepreset clickhouse-standalone
```

The provider also appears as **Installed** in the Plugin Hub:

![Altinity ClickHouse provider installed from the Plugin Hub](../../images/v2-clickhouse-provider-installed.png)

## 2. Create the namespace

```sh
kubectl create namespace clickhouse-demo
```

## 3. Create the Instance

Save this as `analytics-db.yaml`:

```yaml title="analytics-db.yaml"
apiVersion: core.openeverest.io/v1
kind: Instance
metadata:
  name: analytics-db
  namespace: clickhouse-demo
spec:
  providerRef:
    name: altinity-clickhouse
  topology:
    type: standalone
  deletionPolicy: Orphan
  components:
    engine:
      type: clickhouse
      replicas: 1
      resources:
        requests:
          cpu: "1"
          memory: 4Gi
        limits:
          cpu: "1"
          memory: 4Gi
      storage:
        size: 10Gi
```

Apply it:

```sh
kubectl apply -f analytics-db.yaml
```

`Orphan` leaves the provider-managed ClickHouse resources when the OpenEverest
`Instance` is deleted. Choose `Cascade` instead when deleting the instance
should also delete the managed workload. Data-retention choices do not replace
backups; plan backups independently.

To inspect the versions and topologies supported by the installed provider:

```sh
kubectl get provider altinity-clickhouse -o yaml
```

## 4. Verify the deployment

Watch the OpenEverest status:

```sh
kubectl get instances -n clickhouse-demo -w
```

Expected final state:

```text
NAME           PROVIDER              AVAILABLE   STATUS   AGE
analytics-db   altinity-clickhouse   True        Ready    1m
```

Verify the Altinity resource and ClickHouse pod:

```sh
kubectl get clickhouseinstallation analytics-db -n clickhouse-demo
kubectl get pods -n clickhouse-demo
kubectl get svc clickhouse-analytics-db -n clickhouse-demo
```

The UI reports the same result on the **Instances** page:

![A ready standalone ClickHouse instance in OpenEverest](../../images/v2-clickhouse-instance-ready.png)

If the status remains `Creating` or `ApplyingChanges`, inspect the instance
conditions and the provider logs:

```sh
kubectl describe instance analytics-db -n clickhouse-demo
kubectl logs -n openeverest-system \
  deployment/provider-altinity-clickhouse
```

## 5. Write and read through the HTTP endpoint

OpenEverest writes `analytics-db-conn`. The `uri` key includes the in-cluster
HTTP endpoint and URL-encoded administrative credentials.

Save this as `verify-analytics-db.yaml`:

```yaml title="verify-analytics-db.yaml"
apiVersion: batch/v1
kind: Job
metadata:
  name: verify-analytics-db
  namespace: clickhouse-demo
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
                  name: analytics-db-conn
                  key: uri
          command: ["sh", "-ec"]
          args:
            - >-
              curl --fail --silent --show-error --data-binary
              'DROP TABLE IF EXISTS default.howto_probe' "$URI";
              curl --fail --silent --show-error --data-binary
              'CREATE TABLE default.howto_probe (id UInt8, name String)
              ENGINE = Memory' "$URI";
              curl --fail --silent --show-error --data-binary
              "INSERT INTO default.howto_probe VALUES
              (1, 'OpenEverest')" "$URI";
              curl --fail --silent --show-error --data-binary
              'SELECT id, name FROM default.howto_probe' "$URI"
```

Run it:

```sh
kubectl apply -f verify-analytics-db.yaml
kubectl wait --for=condition=complete \
  job/verify-analytics-db -n clickhouse-demo --timeout=5m
kubectl logs job/verify-analytics-db -n clickhouse-demo
```

Expected output:

```text
1	OpenEverest
```

The `Memory` engine keeps this test table only for the current server process.
Use a persistent ClickHouse table engine for application data.

## Move to a replicated topology

A standalone instance has no ClickHouse replicas or Keeper quorum. Use the
provider's `replicated` topology when the workload needs replica placement,
distributed queries, or planned shard growth. It adds Keeper resources and
the topology's `numShards` parameter; size each shard and Keeper member for the
workload.

Inspect the supported topology schema before creating a replicated instance:

```sh
kubectl get provider altinity-clickhouse \
  -o jsonpath='{.spec.topologies.replicated}'
```

## Next steps

- [Connect to an instance](../general/connect-to-instance.md)
- [Configure backup storage](../../backups_and_restore/backup_storage.md)
- [Require a specific TLS policy](../../security/database_tls.md)
- [Change and delete instances](../../use/manage_instances.md)
