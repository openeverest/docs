# Create a Neo4j Community instance

Create a Community standalone Neo4j instance, verify the OpenEverest status,
and run a Cypher write/read query over the TLS-protected Bolt endpoint.

This example deliberately uses the Community edition. Enterprise clustering
and analytics/read pools require an explicit Enterprise license decision and
are not enabled implicitly.

## Prerequisites

You need:

- a Kubernetes cluster in the provider's supported version range;
- a compatible OpenEverest installation in `openeverest-system` (an installation upgraded from OpenEverest 1.x runs in `everest-system`: use that namespace in the commands below);
- Helm 3 and `kubectl` configured for the cluster;
- cert-manager for the default TLS setup;
- a default StorageClass or an explicitly selected StorageClass.

Install cert-manager if it is not already present:

```sh
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true
```

## 1. Install the provider

Install the Neo4j provider and its bundled operator:

```sh
helm install provider-neo4j \
  oci://ghcr.io/openeverest/charts/provider-neo4j \
  --namespace openeverest-system
```

Verify that the provider and Community standalone preset are available:

```sh
kubectl get provider neo4j
kubectl get clusterinstancepreset neo4j-standalone
```

The provider also appears as **Installed** in the Plugin Hub:

![Neo4j provider installed from the Plugin Hub](../../images/v2-neo4j-provider-installed.png)

## 2. Create the namespace

```sh
kubectl create namespace neo4j-demo
```

## 3. Create the Instance

Save this as `graph-db.yaml`:

```yaml title="graph-db.yaml"
apiVersion: core.openeverest.io/v1
kind: Instance
metadata:
  name: graph-db
  namespace: neo4j-demo
spec:
  providerRef:
    name: neo4j
  topology:
    type: standalone
  deletionPolicy: Cascade
  components:
    engine:
      type: neo4j
      replicas: 1
      resources:
        requests:
          cpu: 500m
          memory: 2Gi
        limits:
          cpu: "1"
          memory: 2Gi
      storage:
        size: 10Gi
```

Apply it:

```sh
kubectl apply -f graph-db.yaml
```

The provider uses its current default Neo4j version when `spec.version` is
omitted. Set a version only when the workload requires it, and select one from
the installed provider:

```sh
kubectl get provider neo4j -o yaml
```

TLS is required by default. The provider creates an instance CA through
cert-manager and publishes it in the connection Secret.

## 4. Verify the deployment

Watch the OpenEverest status:

```sh
kubectl get instances -n neo4j-demo -w
```

Expected final state:

```text
NAME       PROVIDER   AVAILABLE   STATUS   AGE
graph-db   neo4j      True        Ready    1m
```

Verify the Neo4j operator resource and server pod:

```sh
kubectl get neo4j graph-db -n neo4j-demo
kubectl get pods -n neo4j-demo
kubectl get svc graph-db -n neo4j-demo
```

The UI reports the same result on the **Instances** page:

![A ready Neo4j Community instance in OpenEverest](../../images/v2-neo4j-instance-ready.png)

If the status remains `Creating` or `ApplyingChanges`, inspect the instance,
certificate resources, and provider logs:

```sh
kubectl describe instance graph-db -n neo4j-demo
kubectl get certificate,issuer -n neo4j-demo
kubectl logs -n openeverest-system deployment/provider-neo4j
```

## 5. Run a Cypher query over TLS

OpenEverest writes `graph-db-conn`. It contains the Bolt URI, username,
password, and CA certificate. Java clients, including `cypher-shell`, need a
Java truststore that contains this CA.

Save this as `verify-graph-db.yaml`:

```yaml title="verify-graph-db.yaml"
apiVersion: batch/v1
kind: Job
metadata:
  name: verify-graph-db
  namespace: neo4j-demo
spec:
  activeDeadlineSeconds: 120
  backoffLimit: 0
  ttlSecondsAfterFinished: 300
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: cypher-shell
          image: neo4j:community
          env:
            - name: NEO4J_URI
              valueFrom:
                secretKeyRef:
                  name: graph-db-conn
                  key: uri
            - name: NEO4J_USERNAME
              valueFrom:
                secretKeyRef:
                  name: graph-db-conn
                  key: username
            - name: NEO4J_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: graph-db-conn
                  key: password
          volumeMounts:
            - name: connection-ca
              mountPath: /connection
              readOnly: true
          command: ["sh", "-ec"]
          args:
            - >-
              keytool -importcert -noprompt -alias neo4j-ca
              -file /connection/ca.crt -keystore /tmp/truststore.p12
              -storetype PKCS12 -storepass changeit;
              export JAVA_TOOL_OPTIONS='-Djavax.net.ssl.trustStore=/tmp/truststore.p12
              -Djavax.net.ssl.trustStorePassword=changeit';
              exec cypher-shell --non-interactive --format plain
              "MERGE (n:HowTo {name: 'OpenEverest'})
              RETURN n.name AS node;"
      volumes:
        - name: connection-ca
          secret:
            secretName: graph-db-conn
            items:
              - key: ca.crt
                path: ca.crt
```

Run it:

```sh
kubectl apply -f verify-graph-db.yaml
kubectl wait --for=condition=complete \
  job/verify-graph-db -n neo4j-demo --timeout=5m
kubectl logs job/verify-graph-db -n neo4j-demo
```

Expected result:

```text
node
"OpenEverest"
```

The Job authenticates through environment variables sourced from the Secret;
it does not place the password in the container command line.

## Choose Enterprise only when needed

Neo4j's `cluster` topology requires the Enterprise edition. It has primary,
analytics, and read-pool components, and you must explicitly accept the Neo4j
Enterprise license for the provider to create it. Review the licensing terms
and workload requirements before selecting that topology.

Inspect the installed provider rather than assuming Community and Enterprise
share the same component schema:

```sh
kubectl get provider neo4j \
  -o jsonpath='{.spec.topologies.cluster}'
```

## Next steps

- [Connect to an instance](../general/connect-to-instance.md)
- [TLS for database instances](../../security/database_tls.md)
- [Configure backup storage](../../backups_and_restore/backup_storage.md)
- [Change and delete instances](../../use/manage_instances.md)
