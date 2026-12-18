# Create a PostgreSQL instance with CloudNativePG

Create a highly available PostgreSQL instance with the CloudNativePG provider,
then verify the OpenEverest `Instance`, the CloudNativePG `Cluster`, and a real
database connection.

This guide uses CloudNativePG as the default PostgreSQL provider. OpenEverest's
`Instance` workflow remains provider-independent; if you need a capability
provided by another PostgreSQL provider, select it in the
[Plugin Hub](../../extend/hub.md) and use its documented component schema.

## Prerequisites

You need:

- a Kubernetes cluster with a default StorageClass;
- OpenEverest 2.0.0-alpha.1 installed in `everest-system`;
- Helm 3 and `kubectl` configured for the cluster;
- cert-manager, which the provider's Barman Cloud Plugin requires.

If cert-manager is not installed:

```sh
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --version v1.22.0 \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true
```

## 1. Install the provider

Install the CloudNativePG provider and its bundled operator and Barman Cloud
Plugin:

```sh
helm install provider-cloudnative-pg \
  oci://ghcr.io/openeverest/charts/provider-cloudnative-pg \
  --version 0.4.7 \
  --namespace everest-system
```

Verify the provider registered and its preset is available:

```sh
kubectl get provider provider-cloudnative-pg
kubectl get clusterinstancepreset postgresql-replicaset
```

The provider also appears as **Installed** in the Plugin Hub:

![CloudNativePG provider installed from the Plugin Hub](../../images/v2-cnpg-provider-installed.png)

## 2. Create the namespace

```sh
kubectl create namespace demo
```

## 3. Create the Instance

Save this as `orders-db.yaml`:

```yaml title="orders-db.yaml"
apiVersion: core.openeverest.io/v1alpha1
kind: Instance
metadata:
  name: orders-db
  namespace: demo
spec:
  providerRef:
    name: provider-cloudnative-pg
  topology:
    type: replicaSet
  version: "18.7"
  deletionPolicy: Cascade
  components:
    engine:
      type: postgresql
      replicas: 3
      resources:
        requests:
          cpu: "500m"
          memory: 1Gi
        limits:
          cpu: "1"
          memory: 1Gi
      storage:
        size: 5Gi
```

Apply it:

```sh
kubectl apply -f orders-db.yaml
```

The manifest is deliberately explicit. For production, choose CPU, memory,
storage size, PostgreSQL version, and replica count for your workload. You can
also start with the provider's `postgresql-replicaset` preset:

```sh
kubectl get clusterinstancepreset postgresql-replicaset -o yaml
```

## 4. Verify the deployment

Watch the OpenEverest status:

```sh
kubectl get instances -n demo -w
```

Expected final state:

```text
NAME        PROVIDER                  VERSION   AVAILABLE   STATUS   AGE
orders-db   provider-cloudnative-pg   18.7      True        Ready    3m
```

Verify that CloudNativePG reports a healthy three-instance cluster:

```sh
kubectl get cluster orders-db -n demo
kubectl get pods -n demo
```

The UI shows the same result on the **Instances** page:

![A ready CloudNativePG instance in OpenEverest](../../images/v2-cnpg-instance-ready.png)

If the status remains `Creating` or `ApplyingChanges`, inspect the instance
conditions and the provider logs:

```sh
kubectl describe instance orders-db -n demo
kubectl logs -n everest-system \
  deployment/provider-cloudnative-pg
```

## 5. Verify a database connection

OpenEverest writes the connection information to `orders-db-conn`. To test it
without copying credentials into a manifest, reference the `uri` key directly
from the Secret in a temporary Job:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: verify-orders-db
  namespace: demo
spec:
  ttlSecondsAfterFinished: 300
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: psql
          image: postgres:18.7
          env:
            - name: URI
              valueFrom:
                secretKeyRef:
                  name: orders-db-conn
                  key: uri
          command: ["sh", "-ec"]
          args:
            - >-
              exec psql "$URI" -v ON_ERROR_STOP=1 -Atc
              "SELECT current_database(), current_user,
              split_part(current_setting('server_version'), ' ', 1);"
```

Run it and inspect the result:

```sh
kubectl apply -f verify-orders-db.yaml
kubectl wait --for=condition=complete \
  job/verify-orders-db -n demo --timeout=5m
kubectl logs job/verify-orders-db -n demo
```

Expected output:

```text
app|app|18.7
```

:::note

Kubernetes does not rename Secret keys imported with `envFrom`. Map the
lowercase `uri` key explicitly, as shown above, before using `$URI`.

:::

## Next steps

- [Connect an application to the instance](../general/connect-to-instance.md)
- [Configure backup storage](../../backups_and_restore/backup_storage.md)
- [Require a specific TLS policy](../../security/database_tls.md)
- [Scale and update instances](../../use/manage_instances.md)
