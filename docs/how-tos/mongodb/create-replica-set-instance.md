# Create a MongoDB replica set

Create a three-member MongoDB 8.0 replica set with OpenEverest, then verify its
primary and secondary states and connect over TLS.

This guide uses the Percona Server for MongoDB provider as a concrete example.
The OpenEverest `Instance` workflow remains provider-independent; component
types, topology names, and supported versions are defined by the installed
provider.

## Prerequisites

You need:

- a Kubernetes cluster with a default StorageClass;
- a compatible OpenEverest installation in `openeverest-system` (an installation upgraded from OpenEverest 1.x runs in `everest-system`: use that namespace in the commands below);
- Helm 3 and `kubectl` configured for the cluster.

Before installing a provider, check the versions and Kubernetes compatibility
listed on its Plugin Hub page and in its release notes.

## 1. Install the provider

Install the Percona Server for MongoDB provider and its bundled operator:

```sh
helm install provider-percona-server-mongodb \
  oci://ghcr.io/openeverest/charts/provider-percona-server-mongodb \
  --namespace openeverest-system
```

Verify that the provider and its replica-set preset are available:

```sh
kubectl get provider percona-server-mongodb
kubectl get clusterinstancepreset psmdb-replicaset
```

The provider also appears as **Installed** in the Plugin Hub:

![Percona Server for MongoDB provider installed from the Plugin Hub](../../images/v2-mongodb-provider-installed.png)

## 2. Create the namespace

```sh
kubectl create namespace mongodb-demo
```

## 3. Create the Instance

Save this as `catalog-db.yaml`:

```yaml title="catalog-db.yaml"
apiVersion: core.openeverest.io/v1
kind: Instance
metadata:
  name: catalog-db
  namespace: mongodb-demo
spec:
  providerRef:
    name: percona-server-mongodb
  topology:
    type: replicaSet
  deletionPolicy: Cascade
  components:
    engine:
      type: mongod
      replicas: 3
      resources:
        requests:
          cpu: 500m
          memory: 2G
        limits:
          cpu: "1"
          memory: 4G
      storage:
        size: 10Gi
    backupAgent:
      type: backup
```

Apply it:

```sh
kubectl apply -f catalog-db.yaml
```

Three members provide one primary and two replicas for failover. The
`backupAgent` component enables provider-managed backup operations; remove it
if the deployment will not use backups.

To inspect the versions, topologies, and component schema supported by the
installed provider:

```sh
kubectl get provider percona-server-mongodb -o yaml
```

## 4. Verify the deployment

Watch the OpenEverest status:

```sh
kubectl get instances -n mongodb-demo -w
```

Expected final state:

```text
NAME         PROVIDER                 AVAILABLE   STATUS   AGE
catalog-db   percona-server-mongodb   True        Ready    3m
```

Verify the operator resource and all three MongoDB pods:

```sh
kubectl get perconaservermongodb catalog-db -n mongodb-demo
kubectl get pods -n mongodb-demo
```

The provider reports the three member endpoints in the
`PerconaServerMongoDB` resource and marks the cluster `ready`.

The UI reports the same result on the **Instances** page:

![A ready Percona Server for MongoDB instance in OpenEverest](../../images/v2-mongodb-instance-ready.png)

If the status remains `Creating` or `ApplyingChanges`, inspect the instance
conditions and the provider logs:

```sh
kubectl describe instance catalog-db -n mongodb-demo
kubectl logs -n openeverest-system \
  deployment/provider-percona-server-mongodb
```

## 5. Verify the replica set over TLS

OpenEverest writes connection information to `catalog-db-conn`, including a
full replica-set URI and the provider's `ca.crt`.

Save this as `verify-catalog-db.yaml`:

```yaml title="verify-catalog-db.yaml"
apiVersion: batch/v1
kind: Job
metadata:
  name: verify-catalog-db
  namespace: mongodb-demo
spec:
  ttlSecondsAfterFinished: 300
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: mongosh
          image: mongo:8
          env:
            - name: URI
              valueFrom:
                secretKeyRef:
                  name: catalog-db-conn
                  key: uri
          volumeMounts:
            - name: connection-ca
              mountPath: /connection
              readOnly: true
          command: ["sh", "-ec"]
          args:
            - >-
              exec mongosh "$URI" --tlsCAFile /connection/ca.crt --quiet
              --eval 'JSON.stringify({members: rs.status().members.length,
              states: rs.status().members.map(m => m.stateStr).sort()})'
      volumes:
        - name: connection-ca
          secret:
            secretName: catalog-db-conn
            items:
              - key: ca.crt
                path: ca.crt
```

Run it:

```sh
kubectl apply -f verify-catalog-db.yaml
kubectl wait --for=condition=complete \
  job/verify-catalog-db -n mongodb-demo --timeout=5m
kubectl logs job/verify-catalog-db -n mongodb-demo
```

Expected output:

```json
{"members":3,"states":["PRIMARY","SECONDARY","SECONDARY"]}
```

This confirms that the client reached the replica set over TLS, and that one
primary and two healthy secondaries are available.

## When to use a sharded topology

Use the provider's `sharded` topology when a replica set no longer fits the
data volume or throughput requirements, or when you need to partition data.
It adds shards, config-server members, and `mongos` proxy components. Sharding
does not replace schema and shard-key design, so start with a replica set
unless you have a measured requirement.

Inspect the installed provider's sharded parameters before creating one:

```sh
kubectl get provider percona-server-mongodb \
  -o jsonpath='{.spec.topologies.sharded}'
```

## Next steps

- [Connect to an instance](../general/connect-to-instance.md)
- [Configure backup storage](../../backups_and_restore/backup_storage.md)
- [Require a specific TLS policy](../../security/database_tls.md)
- [Change and delete instances](../../use/manage_instances.md)
