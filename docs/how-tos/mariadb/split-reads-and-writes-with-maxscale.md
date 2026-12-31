# Split reads and writes with MaxScale

Create a MariaDB primary with two replicas behind MaxScale. Applications use a
single endpoint: MaxScale sends writes to the primary and spreads reads over the
replicas.

:::warning[MaxScale license]

MaxScale is not open source. It is licensed under the
[Business Source License](https://mariadb.com/bsl11/), which limits production
use without a subscription. Check the terms before you enable it. Without
MaxScale, the same instance works and its endpoint is the primary.

:::

## Prerequisites

You need:

- a Kubernetes cluster with at least three nodes and a default StorageClass;
- a compatible OpenEverest installation in `openeverest-system` (if yours runs in another namespace, such as `everest-system`, use that in the commands below);
- Helm 3 and `kubectl` configured for the cluster;
- an S3-compatible bucket for a [backup storage](../../backups_and_restore/backup_storage.md), which the instance uses to rebuild a replica after a failover.

## 1. Install the provider

Install the MariaDB provider and its bundled operator. Skip this step if the
provider is already installed:

```sh
helm install provider-mariadb \
  oci://ghcr.io/openeverest/charts/provider-mariadb \
  --namespace openeverest-system
```

Verify that the provider registered:

```sh
kubectl get provider mariadb
```

## 2. Create the namespace and the backup storage

```sh
kubectl create namespace mariadb-demo
```

Then [create a BackupStorage](../../backups_and_restore/backup_storage.md) named
`s3-backups` in it, and check that it is accepted:

```sh
kubectl get backupstorage s3-backups -n mariadb-demo
```

## 3. Create the Instance

Save this as `orders-db.yaml`:

```yaml title="orders-db.yaml"
apiVersion: core.openeverest.io/v1
kind: Instance
metadata:
  name: orders-db
  namespace: mariadb-demo
spec:
  providerRef:
    name: mariadb
  topology:
    type: replication
  deletionPolicy: Cascade
  parameters:
    tls:
      mode: requireTLS
  components:
    engine:
      type: mariadb
      replicas: 3
      resources:
        requests:
          cpu: 500m
          memory: 1Gi
        limits:
          cpu: "1"
          memory: 2Gi
      storage:
        size: 10Gi
    proxy:
      type: maxscale
      replicas: 2
      parameters:
        enabled: true
      resources:
        requests:
          cpu: 100m
          memory: 256Mi
        limits:
          cpu: 500m
          memory: 512Mi
  backup:
    enabled: true
    classRef:
      name: mariadb
    storages:
      - storageRef:
          name: s3-backups
```

Apply it:

```sh
kubectl apply -f orders-db.yaml
```

- `engine.replicas` counts all the servers: here, one primary and two replicas.
- `proxy.parameters.enabled` turns MaxScale on. A `proxy` without it has no
  effect.
- `requireTLS` matters here. With the default, `preferTLS`, MaxScale doesn't
  accept TLS from clients, so they would send data unencrypted.
- `backup` names the storage that a broken replica is rebuilt through. Without it,
  a primary that fails usually can't rejoin after a failover, and you are left
  with one server fewer. This doesn't schedule backups: see
  [Create backups](../../backups_and_restore/create_backups.md) for that.

MaxScale works the same way with the `galera` topology.

## 4. Verify the deployment

Watch the OpenEverest status until it is `Ready`:

```sh
kubectl get instances -n mariadb-demo -w
```

Then check the pods:

```sh
kubectl get pods -n mariadb-demo \
  -l core.openeverest.io/instance=orders-db -L k8s.mariadb.com/role
```

```text
NAME                   READY   STATUS    RESTARTS   AGE   ROLE
orders-db-0            2/2     Running   0          3m    primary
orders-db-1            2/2     Running   0          3m    replica
orders-db-2            2/2     Running   0          3m    replica
orders-db-maxscale-0   1/1     Running   0          2m
orders-db-maxscale-1   1/1     Running   0          2m
```

If the instance doesn't become `Ready`, inspect its conditions and the provider
logs:

```sh
kubectl describe instance orders-db -n mariadb-demo
kubectl logs -n openeverest-system deployment/provider-mariadb
```

## 5. See where queries go

The `host` in the `orders-db-conn` Secret is the MaxScale service, and `ca.crt`
is the CA that verifies it. Save this client as `orders-db-client.yaml`:

```yaml title="orders-db-client.yaml"
apiVersion: v1
kind: Pod
metadata:
  name: orders-db-client
  namespace: mariadb-demo
spec:
  containers:
    - name: client
      image: mariadb:lts
      command: ["sleep", "infinity"]
      env:
        - name: DB_HOST
          valueFrom:
            secretKeyRef:
              name: orders-db-conn
              key: host
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: orders-db-conn
              key: username
        - name: MYSQL_PWD
          valueFrom:
            secretKeyRef:
              name: orders-db-conn
              key: password
      volumeMounts:
        - name: ca
          mountPath: /etc/mariadb-ca
          readOnly: true
  volumes:
    - name: ca
      secret:
        secretName: orders-db-conn
        items:
          - key: ca.crt
            path: ca.crt
```

Start it:

```sh
kubectl apply -f orders-db-client.yaml
kubectl wait --for=condition=Ready pod/orders-db-client \
  -n mariadb-demo --timeout=2m
```

Ask for the server name once as a plain read, and once inside a transaction:

```sh
kubectl exec -i -n mariadb-demo orders-db-client -- sh -c \
  'mariadb --host="$DB_HOST" --user="$DB_USER" --ssl-ca=/etc/mariadb-ca/ca.crt --table everest' <<'SQL'
SELECT @@hostname AS plain_read;
START TRANSACTION;
SELECT @@hostname AS in_transaction;
COMMIT;
SQL
```

```text
+-------------+
| plain_read  |
+-------------+
| orders-db-2 |
+-------------+
+----------------+
| in_transaction |
+----------------+
| orders-db-0    |
+----------------+
```

A replica answers the plain read. The transaction goes to the primary, because
it could contain writes. `START TRANSACTION READ ONLY` goes to a replica.

## 6. Read your own writes

Replication is asynchronous, so a replica can be slightly behind. A read right
after a write can miss that write. When a read must see it, put both in one
transaction, which runs on the primary:

```sh
kubectl exec -i -n mariadb-demo orders-db-client -- sh -c \
  'mariadb --host="$DB_HOST" --user="$DB_USER" --ssl-ca=/etc/mariadb-ca/ca.crt --table everest' <<'SQL'
CREATE TABLE orders (id INT PRIMARY KEY, item VARCHAR(50));
START TRANSACTION;
INSERT INTO orders VALUES (1, 'keyboard');
SELECT * FROM orders;
COMMIT;
SQL
```

```text
+----+----------+
| id | item     |
+----+----------+
|  1 | keyboard |
+----+----------+
```

Check your framework or ORM too: many of them commit each statement on its own
unless you open a transaction.

## 7. Test a failover

Delete the primary pod:

```sh
PRIMARY=$(kubectl get mariadb orders-db -n mariadb-demo \
  -o jsonpath='{.status.currentPrimary}')
kubectl delete pod "$PRIMARY" -n mariadb-demo --wait=false
```

The operator promotes a replica and MaxScale follows it. Until then, usually for
less than a minute, new connections and writes fail and the instance is not
`Available`. Wait for the new primary:

```sh
kubectl get mariadb orders-db -n mariadb-demo -w
```

Once `PRIMARY` names another pod, press `Ctrl+C` and write through the same endpoint:

```sh
kubectl exec -i -n mariadb-demo orders-db-client -- sh -c \
  'mariadb --host="$DB_HOST" --user="$DB_USER" --ssl-ca=/etc/mariadb-ca/ca.crt --table everest' <<'SQL'
START TRANSACTION;
INSERT INTO orders VALUES (2, 'mouse');
SELECT @@hostname, COUNT(*) FROM orders;
COMMIT;
SQL
```

```text
+-------------+----------+
| @@hostname  | COUNT(*) |
+-------------+----------+
| orders-db-1 |        2 |
+-------------+----------+
```

If you get a connection error, MaxScale hasn't noticed the new primary yet: try
again after a few seconds. Applications need the same retry logic.

Meanwhile the operator rebuilds the old primary as a replica from a fresh copy of
the data, staged in the backup storage. The instance is `Ready` again when that is
done, which takes longer with more data.

## Clean up

```sh
kubectl delete pod orders-db-client -n mariadb-demo
kubectl delete instance orders-db -n mariadb-demo
```

## Next steps

- [Recover MariaDB to a point in time](recover-to-a-point-in-time.md)
- [Expose an instance](../general/expose-instance.md)
- [TLS for database instances](../../security/database_tls.md)
- [Change and delete instances](../../use/manage_instances.md)
