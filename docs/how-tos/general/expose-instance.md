# Expose an instance

Expose an Instance only when clients cannot reach it inside the Kubernetes
cluster. Start with `ClusterIP`, use port forwarding for temporary operator
access, and create a NodePort or LoadBalancer only for a deliberate network
design.

An exposed database or model endpoint is no longer protected by the cluster
network boundary. Configure TLS, authentication, source-address restrictions,
and cloud or on-premises firewalls before accepting production traffic.

## Prerequisites

You need:

- an Instance in **Ready** state;
- a provider that supports service exposure for the selected component;
- a DNS name and certificate plan for external TLS;
- a list of client networks allowed to connect;
- permission to update the Instance and inspect Services.

Providers decide which components can be exposed. For example, a PostgreSQL
provider can expose an engine or proxy, while a sharded technology can expose
only its router. Inspect the installed provider's component schema:

```sh
kubectl get provider <provider-name> -o yaml
```

## Choose an access path

| Method | Use for | Main tradeoff |
| --- | --- | --- |
| `ClusterIP` | Applications inside the cluster | Not reachable from outside Kubernetes |
| Port forward | Temporary operator or developer access | Client and terminal must stay running |
| `NodePort` | Clusters without a managed load balancer | Every client must know a node address and port; firewalling is your responsibility |
| `LoadBalancer` | Stable external access on a supported cloud or platform | Usually public unless source ranges or a firewall restrict it |

Do not expose an Instance only to make an internal problem easier to debug.
Prefer port forwarding for short-lived access.

## Expose with a provider-supported Service

Providers express exposure under a component's `service` field. The example
below exposes the primary-write service of a CloudNativePG engine:

```yaml
spec:
  components:
    engine:
      service:
        serviceType: NodePort
```

Apply it:

```sh
kubectl patch instance orders-db -n demo --type=merge \
  -p '{"spec":{"components":{"engine":{"service":{"serviceType":"NodePort"}}}}}'
```

For a LoadBalancer:

```sh
kubectl patch instance orders-db -n demo --type=merge \
  -p '{"spec":{"components":{"engine":{"service":{"serviceType":"LoadBalancer","loadBalancerService":{"sourceRanges":["198.51.100.0/24"]}}}}}}'
```

Replace `198.51.100.0/24` with the client CIDRs. On a cloud load balancer,
these values can become part of the platform firewall. Confirm the rendered
Service and the cloud-side result; provider support and cloud-controller
behavior differ.

## Verify the Service

Wait for the Instance to remain Ready:

```sh
kubectl get instance orders-db -n demo -w
```

Inspect the provider-created Services:

```sh
kubectl get services -n demo -o wide
```

For NodePort, verify that the expected port has a `nodePort`. For LoadBalancer,
wait for both an address and the intended source ranges:

```sh
kubectl get service orders-db-rw-lb -n demo -o json \
  | jq '{type: .spec.type,
         ports: .spec.ports,
         sourceRanges: .spec.loadBalancerSourceRanges,
         ingress: .status.loadBalancer.ingress}'
```

Service names are provider-specific. Use labels and `kubectl get services`
instead of assuming the example service name.

An address in `status.loadBalancer.ingress` proves that the cloud controller
created the external endpoint. It does not prove that an authorized client can
connect or that the intended firewall policy was applied.

## Connect without weakening TLS

TLS encryption and server-identity verification are separate requirements.
Do not replace `verify-full` with `require` or skip verification merely
because the external address differs from the Instance's in-cluster hostname.

For PostgreSQL and other clients that can separate the certificate hostname
from the network address, keep the Instance host for verification and set the
external address separately:

```sh
export PGHOST=orders-db-rw.demo.svc.cluster.local
export PGHOSTADDR=<node-ip-or-load-balancer-ip>
export PGPORT=<node-or-load-balancer-port>
export PGSSLMODE=verify-full
export PGSSLROOTCERT=ca.crt
```

`PGHOST` is the name covered by the server certificate; `PGHOSTADDR` is the
address used for the network connection. Clients without this separation
usually need a DNS record whose name is present in the certificate.

When a provider supports custom DNS names, add the external name to the
Instance's TLS settings before exposing it:

```yaml
spec:
  parameters:
    tls:
      additionalNames:
        - orders-db.example.com
```

Changing certificate names can require a rolling restart and maintenance
approval. Create the DNS record after the LoadBalancer address is assigned,
then verify the full client connection with the `ca.crt` from
`<instance>-conn`.

## Restrict the network

Source ranges are only one layer. For public or cross-network access:

- restrict LoadBalancer source CIDRs;
- add cloud firewall, security-group, or on-premises ACL rules;
- prefer a private load balancer when the platform supports it;
- apply NetworkPolicies to the rest of the workload;
- restrict the database account and rotate its credentials;
- monitor failed connections and unexpected client networks.

NodePort services do not inherit LoadBalancer source ranges. Restrict node
ports through the cluster's firewall and security groups, or avoid NodePort
when a protected LoadBalancer is available.

Do not publish an endpoint as `0.0.0.0/0` unless unrestricted access is an
explicit requirement.

## Verify from a client

Test with the same client and TLS configuration the application will use.
For PostgreSQL:

```sh
psql --set=ON_ERROR_STOP=1 \
  --tuples-only \
  --command 'SELECT current_database(), current_user;'
```

For another technology, use its client and verify:

1. DNS or network routing reaches the endpoint.
2. The firewall allows the expected client address.
3. Authentication succeeds.
4. TLS certificate verification succeeds for the exact hostname.
5. The client can perform a read or a provider-safe health operation.

Testing without certificate verification does not validate the production
connection plan.

## Revert exposure

Return the component to its default internal Service:

```sh
kubectl patch instance orders-db -n demo --type=merge \
  -p '{"spec":{"components":{"engine":{"service":{"serviceType":"ClusterIP"}}}}}'
```

`ClusterIP` is the default of `serviceType`, so removing `serviceType` from the
Instance has the same effect. With GitOps, deleting `serviceType` from the
manifest in Git returns the component to `ClusterIP`.

Verify that the external Service is gone or has no public address and that the
cloud provider removes its load-balancer resource. Also remove DNS records and
temporary firewall rules.

## Next steps

- [Connect an application securely](connect-to-instance.md)
- [TLS for database instances](../../security/database_tls.md)
- [Pod scheduling](../../administer/pod_scheduling.md)
- [Change and delete instances](../../use/manage_instances.md)
