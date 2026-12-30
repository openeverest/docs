# Create a MySQL Group Replication instance

Create a highly available MySQL 8.4 instance with Group Replication, route
applications through HAProxy, and verify that all three MySQL members are
online.

This guide uses the Percona Server for MySQL provider as a concrete example.
Keep the workflow technology-focused: the `Instance` CR is the stable
OpenEverest interface, while provider names, topologies, components, and
version bundles come from the installed provider.

## Prerequisites

You need:

- a Kubernetes cluster with a default StorageClass;
- a compatible OpenEverest installation in `openeverest-system` (an installation upgraded from OpenEverest 1.x runs in `everest-system`: use that namespace in the commands below);
- Helm 3 and `kubectl` configured for the cluster.

Before installing a provider, check the versions and Kubernetes compatibility
listed on its Plugin Hub page and in its release notes.

## 1. Install the provider

Install the Percona Server for MySQL provider and its bundled operator:

```sh
helm install provider-percona-server-mysql \
  oci://ghcr.io/openeverest/charts/provider-percona-server-mysql \
  --namespace openeverest-system
```

Verify that the provider registered:

```sh
kubectl get provider percona-server-mysql
```

It also appears as **Installed** in the Plugin Hub:

![Percona Server for MySQL provider installed from the Plugin Hub](../../images/v2-mysql-provider-installed.png)

## 2. Create the namespace

```sh
kubectl create namespace mysql-demo
```

## 3. Create the Instance

Save this as `inventory-db.yaml`:

```yaml title="inventory-db.yaml"
apiVersion: core.openeverest.io/v1
kind: Instance
metadata:
  name: inventory-db
  namespace: mysql-demo
spec:
  providerRef:
    name: percona-server-mysql
  topology:
    type: groupreplication
  deletionPolicy: Cascade
  components:
    engine:
      type: mysql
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
    proxy:
      type: haproxy
      replicas: 1
      resources:
        requests:
          cpu: 200m
          memory: 256Mi
        limits:
          cpu: 500m
          memory: 512Mi
```

Apply it:

```sh
kubectl apply -f inventory-db.yaml
```

Group Replication requires a group of compatible MySQL members; this example
uses three. HAProxy provides one stable connection endpoint for applications.
For production, size the engine and proxy from workload and availability
requirements rather than copying this validation-sized example.

To inspect the versions and topologies supported by the installed provider:

```sh
kubectl get provider percona-server-mysql -o yaml
```

## 4. Verify the deployment

Watch the OpenEverest status:

```sh
kubectl get instances -n mysql-demo -w
```

Expected final state:

```text
NAME           PROVIDER               AVAILABLE   STATUS   AGE
inventory-db   percona-server-mysql   True        Ready    4m
```

Verify that the operator created three MySQL pods and one HAProxy pod:

```sh
kubectl get perconaservermysql inventory-db -n mysql-demo
kubectl get pods -n mysql-demo
kubectl get svc inventory-db-haproxy -n mysql-demo
```

The UI reports the same result on the **Instances** page:

![A ready Percona Server for MySQL instance in OpenEverest](../../images/v2-mysql-instance-ready.png)

If the status remains `Creating` or `ApplyingChanges`, inspect the instance
conditions and the provider logs:

```sh
kubectl describe instance inventory-db -n mysql-demo
kubectl logs -n openeverest-system \
  deployment/provider-percona-server-mysql
```

## 5. Verify MySQL and Group Replication

OpenEverest writes connection information to `inventory-db-conn`. Unlike
providers that publish a complete URI, this provider publishes the individual
`host`, `port`, `username`, `password`, and `ca.crt` keys.

Save this as `verify-inventory-db.yaml`:

```yaml title="verify-inventory-db.yaml"
apiVersion: batch/v1
kind: Job
metadata:
  name: verify-inventory-db
  namespace: mysql-demo
spec:
  ttlSecondsAfterFinished: 300
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: mysql
          image: mysql:8
          env:
            - name: MYSQL_HOST
              valueFrom:
                secretKeyRef:
                  name: inventory-db-conn
                  key: host
            - name: MYSQL_TCP_PORT
              valueFrom:
                secretKeyRef:
                  name: inventory-db-conn
                  key: port
            - name: MYSQL_USER
              valueFrom:
                secretKeyRef:
                  name: inventory-db-conn
                  key: username
            - name: MYSQL_PWD
              valueFrom:
                secretKeyRef:
                  name: inventory-db-conn
                  key: password
          command: ["sh", "-ec"]
          args:
            - >-
              exec mysql --ssl-mode=REQUIRED --batch --skip-column-names
              --execute="SELECT MEMBER_STATE, COUNT(*)
              FROM performance_schema.replication_group_members
              GROUP BY MEMBER_STATE;"
```

Run it:

```sh
kubectl apply -f verify-inventory-db.yaml
kubectl wait --for=condition=complete \
  job/verify-inventory-db -n mysql-demo --timeout=5m
kubectl logs job/verify-inventory-db -n mysql-demo
```

Expected output:

```text
ONLINE  3
```

The second line confirms that all three MySQL members are online in the
replication group.

:::note

`MYSQL_PWD` keeps the database password out of the container's command line and
still allows the MySQL client to authenticate. The Secret remains the source
of the value. Use TLS verification with `ca.crt` for clients that must verify
the server identity; configure the certificate names and client trust as
required by your environment.

:::

## Choose another topology or provider

The same OpenEverest workflow can use a provider's async topology. Async
replication changes failover behavior and can require an orchestrator
component. Other MySQL providers can expose different topologies, proxies, and
backup capabilities; inspect their `Provider` resource rather than assuming
that `mysql`, `proxy`, or `groupreplication` have identical contracts.

## Next steps

- [Connect to an instance](../general/connect-to-instance.md)
- [Configure backup storage](../../backups_and_restore/backup_storage.md)
- [Require a specific TLS policy](../../security/database_tls.md)
- [Change and delete instances](../../use/manage_instances.md)
