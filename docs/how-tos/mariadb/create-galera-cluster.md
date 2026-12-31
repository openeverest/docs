# Create a MariaDB Galera cluster

Create a three-node MariaDB Galera cluster, connect to it with verified TLS,
and check that it keeps accepting writes when a node goes away.

In a Galera cluster every node holds all the data, and a transaction is
replicated to the other nodes before it commits. If you need read scaling
through a proxy or point-in-time recovery instead, see
[Choose a topology](index.md#choose-a-topology).

## Prerequisites

You need:

- a Kubernetes cluster with at least three nodes and a default StorageClass;
- a compatible OpenEverest installation in `openeverest-system` (if yours runs in another namespace, such as `everest-system`, use that in the commands below);
- Helm 3 and `kubectl` configured for the cluster.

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

## 2. Create the namespace

```sh
kubectl create namespace mariadb-demo
```

## 3. Create the Instance

Save this as `shop-db.yaml`:

```yaml title="shop-db.yaml"
apiVersion: core.openeverest.io/v1
kind: Instance
metadata:
  name: shop-db
  namespace: mariadb-demo
spec:
  providerRef:
    name: mariadb
  topology:
    type: galera
  deletionPolicy: Cascade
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
```

Apply it:

```sh
kubectl apply -f shop-db.yaml
```

`replicas` must be an odd number, three or more, so that a majority of nodes
can still agree when one is lost. The provider asks Kubernetes to place the
nodes on different hosts, but still schedules them if there are too few hosts.

The instance runs the provider's default MariaDB version. To list the versions
you can set in `spec.version`:

```sh
kubectl get provider mariadb -o jsonpath='{.spec.versions[*].name}'
```

:::warning

Deleting this Instance also deletes its data. To keep the volumes and
passwords, set `spec.components.engine.parameters.storageReclaimPolicy` to
`Retain`. You can change it at any time before you delete the Instance.

:::

## 4. Verify the deployment

Watch the OpenEverest status until it is `Ready`:

```sh
kubectl get instances -n mariadb-demo -w
```

Then check the pods, with the role the operator gave each of them:

```sh
kubectl get pods -n mariadb-demo \
  -l core.openeverest.io/instance=shop-db -L k8s.mariadb.com/role
```

```text
NAME        READY   STATUS    RESTARTS   AGE   ROLE
shop-db-0   2/2     Running   0          2m    primary
shop-db-1   2/2     Running   0          2m    replica
shop-db-2   2/2     Running   0          2m    replica
```

Galera nodes can all accept writes. The operator still picks one as the
primary and sends client connections to it, which avoids conflicts between
transactions that change the same rows on different nodes.

The UI reports the same result on the **Instances** page:

![A ready MariaDB Galera instance in OpenEverest](../../images/v2-mariadb-instance-ready.png)

If the instance doesn't become `Ready`, inspect its conditions and the provider
logs:

```sh
kubectl describe instance shop-db -n mariadb-demo
kubectl logs -n openeverest-system deployment/provider-mariadb
```

## 5. Connect and check the cluster

OpenEverest writes the connection details to the `shop-db-conn` Secret. This
pod reads them the way an application would, and mounts the CA certificate to
verify the server. Save it as `shop-db-client.yaml`:

```yaml title="shop-db-client.yaml"
apiVersion: v1
kind: Pod
metadata:
  name: shop-db-client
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
              name: shop-db-conn
              key: host
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: shop-db-conn
              key: username
        - name: MYSQL_PWD
          valueFrom:
            secretKeyRef:
              name: shop-db-conn
              key: password
      volumeMounts:
        - name: ca
          mountPath: /etc/mariadb-ca
          readOnly: true
  volumes:
    - name: ca
      secret:
        secretName: shop-db-conn
        items:
          - key: ca.crt
            path: ca.crt
```

Start it:

```sh
kubectl apply -f shop-db-client.yaml
kubectl wait --for=condition=Ready pod/shop-db-client \
  -n mariadb-demo --timeout=2m
```

Check the cluster and write some data:

```sh
kubectl exec -i -n mariadb-demo shop-db-client -- sh -c \
  'mariadb --host="$DB_HOST" --user="$DB_USER" --ssl-ca=/etc/mariadb-ca/ca.crt --table everest' <<'SQL'
SHOW STATUS WHERE Variable_name IN
  ('wsrep_cluster_size', 'wsrep_cluster_status', 'wsrep_local_state_comment');
CREATE TABLE products (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50));
INSERT INTO products (name) VALUES ('keyboard'), ('mouse');
SELECT name FROM products;
SQL
```

Expected output:

```text
+---------------------------+---------+
| Variable_name             | Value   |
+---------------------------+---------+
| wsrep_local_state_comment | Synced  |
| wsrep_cluster_size        | 3       |
| wsrep_cluster_status      | Primary |
+---------------------------+---------+
+----------+
| name     |
+----------+
| keyboard |
| mouse    |
+----------+
```

`wsrep_cluster_size` is the number of connected nodes. `Primary` means that
this node belongs to the majority and accepts writes.

:::note

Generated `AUTO_INCREMENT` values have gaps, such as 3, 6, 9: each node uses its
own offset so that two nodes never generate the same value. Don't rely on them
being consecutive.

:::

## 6. Test a failover

Delete the primary pod:

```sh
PRIMARY=$(kubectl get mariadb shop-db -n mariadb-demo \
  -o jsonpath='{.status.currentPrimary}')
kubectl delete pod "$PRIMARY" -n mariadb-demo --wait=false
```

Wait a few seconds, then write again:

```sh
kubectl exec -i -n mariadb-demo shop-db-client -- sh -c \
  'mariadb --host="$DB_HOST" --user="$DB_USER" --ssl-ca=/etc/mariadb-ca/ca.crt --table everest' <<'SQL'
INSERT INTO products (name) VALUES ('monitor');
SELECT @@hostname, COUNT(*) FROM products;
SQL
```

```text
+------------+----------+
| @@hostname | COUNT(*) |
+------------+----------+
| shop-db-1  |        3 |
+------------+----------+
```

Another node answers, on the same host name, with all the data. Connections
that were open to the deleted pod are dropped, so applications must reconnect
and retry. The deleted pod comes back, catches up, and rejoins as a replica;
the instance is then `Ready` again.

## Clean up

```sh
kubectl delete pod shop-db-client -n mariadb-demo
kubectl delete instance shop-db -n mariadb-demo
```

## Next steps

- [Connect to an instance](../general/connect-to-instance.md)
- [Expose an instance](../general/expose-instance.md)
- [Create backups](../../backups_and_restore/create_backups.md)
- [TLS for database instances](../../security/database_tls.md)
- [Change and delete instances](../../use/manage_instances.md)
