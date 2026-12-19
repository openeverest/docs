# Connect to an instance

Connect from an application by reading the instance's connection Secret in the
instance namespace. This keeps credentials out of application manifests and
lets the client use the provider's current endpoint and CA certificate.

## Prerequisites

You need:

- an Instance in **Ready** state;
- an application or client in the same namespace as the Instance;
- permission to reference the connection Secret when creating the workload;
- the client library or command-line tool for the instance's technology.

## Get the connection details

### In the UI

Open the instance. The **Connection Details** card on the **Overview** tab shows the **Host**, **Port**, **Username** and **Password**, and a ready-to-use **Connection URL**. Use the copy buttons to copy each value.

Seeing the password requires the `read-connection` permission on the instance. Users with read-only access see the instance but not its credentials. See [RBAC](../../administer/rbac.md).

### With kubectl

For every instance, OpenEverest creates a Secret named `<instance>-conn` in
the instance's namespace. Providers use a shared set of key names when the
corresponding connection detail applies:

| Key | Content |
| --- | --- |
| `type` | The technology, for example `postgresql` or `mongodb`. |
| `provider` | The provider that manages the instance. |
| `host` | Host name of the instance's service inside the cluster. |
| `port` | Port number. |
| `username` | User name. |
| `password` | Password. |
| `uri` | Full connection URI, including the credentials. |
| `database` or `model` | Provider-specific database or model identifier. |
| `ca.crt` | CA certificate clients use to verify the server. |

Keys that do not apply to a technology can be absent. For example, a KServe
predictor can publish `host`, `port`, `model`, and `uri` without a username or
password. Inspect the keys before wiring a client:

```sh
kubectl get secret orders-db-conn -n demo \
  -o json | jq -r '.data | keys[]'
```

To print a single value:

```sh
kubectl get secret orders-db-conn -n demo -o jsonpath='{.data.uri}' | base64 --decode
```

Avoid copying this output into a source file, ConfigMap, environment file, or
shell history. An application in Kubernetes should reference the Secret
directly.

### With the API

```sh
curl -H "Authorization: Bearer $TOKEN" \
  https://everest.example.com/v1/clusters/main/namespaces/demo/instances/orders-db/connection
```

See [API](../../API.md).

## Connect from inside the cluster

The `host` in the connection details is a Kubernetes service name, such as `orders-db-pgbouncer.demo.svc`. Applications in the same cluster can connect to it directly.

Kubernetes Secrets are namespaced. Mount or reference `<instance>-conn` from a
Pod in the same namespace as the Instance. If an application runs elsewhere,
make a cross-namespace credential-delivery decision explicitly rather than
copying the connection Secret automatically.

### Example: PostgreSQL application with verified TLS

The following Job uses the connection Secret the same way a long-running
application Deployment would. It maps individual keys to standard libpq
variables, mounts `ca.crt`, and requires certificate and hostname verification:

```yaml title="verify-app-connection.yaml"
apiVersion: batch/v1
kind: Job
metadata:
  name: verify-app-connection
  namespace: demo
spec:
  activeDeadlineSeconds: 120
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: app
          image: postgres:18
          env:
            - name: PGHOST
              valueFrom:
                secretKeyRef:
                  name: orders-db-conn
                  key: host
            - name: PGPORT
              valueFrom:
                secretKeyRef:
                  name: orders-db-conn
                  key: port
            - name: PGDATABASE
              valueFrom:
                secretKeyRef:
                  name: orders-db-conn
                  key: database
            - name: PGUSER
              valueFrom:
                secretKeyRef:
                  name: orders-db-conn
                  key: username
            - name: PGPASSWORD
              valueFrom:
                secretKeyRef:
                  name: orders-db-conn
                  key: password
            - name: PGSSLMODE
              value: verify-full
            - name: PGSSLROOTCERT
              value: /connection/ca.crt
          command: ["psql"]
          args:
            - --set=ON_ERROR_STOP=1
            - --tuples-only
            - --command=SELECT current_database(), current_user;
          volumeMounts:
            - name: database-ca
              mountPath: /connection
              readOnly: true
      volumes:
        - name: database-ca
          secret:
            secretName: orders-db-conn
            items:
              - key: ca.crt
                path: ca.crt
```

Run it:

```sh
kubectl apply -f verify-app-connection.yaml
kubectl wait --for=condition=complete \
  job/verify-app-connection -n demo --timeout=3m
kubectl logs job/verify-app-connection -n demo
```

For a Deployment or StatefulSet, reuse the `env`, `volumeMounts`, and `volumes`
blocks in the application container.

Map `secretKeyRef` values to the variables or configuration fields used by the
application's driver. Do not assume that an `envFrom` import produces the names
a driver expects: Secret keys such as `uri` are lowercase, and `ca.crt` is not a
valid environment-variable name. Explicit mappings also make it clear which
credential fields the workload consumes.

### Credential and endpoint changes

Environment variables are read when a container starts. If a connection Secret
is rotated or its endpoint changes, restart affected Pods so applications load
the new values:

```sh
kubectl rollout restart deployment <application> -n demo
```

Secret volumes update separately, but a client can keep an open connection or a
loaded CA in memory. Reconnect or restart the application according to the
client's behavior. Plan credential rotation and application reconnect behavior
together.

## Connect from outside the cluster

By default, instances are reachable only from inside the cluster. You have two options:

- **Expose the instance.** Providers that support it have an exposure setting — for example **Exposure** in the *Proxy* step of the PostgreSQL provider — where you can choose a `LoadBalancer` or `NodePort` service instead of `ClusterIP`. Change it when you create the instance, or later with **Edit** on the overview card. Restrict access with your cloud provider's load balancer settings or network policies: an exposed instance is reachable by anyone who can reach the load balancer.
- **Forward a port** for a temporary connection from your machine. Use the service from the `host` value:

    ```sh
    kubectl port-forward svc/orders-db-pgbouncer 5432:5432 -n demo
    ```

    Then connect to `localhost:5432` with the user name and password from the connection details.

## Verify the server certificate

Encryption and verification are separate:

- an encrypted connection protects traffic;
- certificate verification checks that the server presents a certificate
  signed by the expected CA for the host name the client uses.

Prefer full verification and the `ca.crt` from the connection Secret. The
client-specific settings differ: for example, PostgreSQL uses
`sslmode=verify-full`, while MongoDB and Neo4j clients use their own TLS and
truststore settings. Keep the hostname from `host` or `uri`; replacing it with
an IP address can fail hostname verification.

If the provider does not publish `ca.crt`, follow that provider's documented
TLS and trust model. To have certificates signed by your own CA, see
[TLS for database instances](../../security/database_tls.md).

## Restrict access to connection details

Access to Kubernetes Secrets and access to an Instance's connection API are
separate controls. Review both:

- who can read Secrets in the Instance namespace;
- who has the OpenEverest `read-connection` permission;
- which ServiceAccounts and workloads can receive the Secret.

Use a dedicated application identity and grant only the namespaces and
resources it needs. See [RBAC](../../administer/rbac.md).

## Change the credentials

To set the initial credentials yourself instead of letting the provider generate
them, reference a Secret in `spec.userSecretRef` when you create the instance.
Rotating that Secret follows provider-specific validation and rollout behavior.
Keep application restarts coordinated with credential changes. See
[Instance](../../crd/instance.md).
