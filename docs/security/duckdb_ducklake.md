# DuckDB and DuckLake security model

OpenEverest separates durable DuckLake state from DuckDB compute. The provider
owns the PostgreSQL catalog, Parquet object path, scoped storage credentials
and recovery contract. The DuckDB plugin owns endpoint, query, job, client and
UI behavior.

Use this model when deciding whether a DuckDB/DuckLake deployment is safe for
your trust boundary. It is a defense-in-depth description, not a guarantee
against a namespace or cluster administrator.

## Protected assets

- catalog metadata and retained Parquet files;
- catalog and object-store credentials;
- endpoint query tokens and OpenEverest user sessions;
- SQL, query results and activity metadata;
- availability of CPU, memory, spill disk and outbound network.

## Trust boundaries

1. The OpenEverest API authenticates users and the plugin backend enforces the
   endpoint grants. UI visibility is not authorization.
2. The backend proxies requests to an endpoint with that endpoint's own token.
   It never returns provider connection Secrets or endpoint tokens to a
   browser.
3. The controller resolves a versioned connection contract and creates one
   endpoint-owned deployment. The provider connection Secret is mounted
   read-only.
4. The endpoint runtime validates, bounds and accounts for a query before the
   DuckDB child executes it.
5. The DuckDB child starts with provider-approved startup SQL, then receives a
   Linux Landlock sandbox and a Kubernetes egress policy.
6. Catalog and object storage are external trust domains governed by provider
   capability declarations, scoped credentials and backend policy.

## Controls in the plugin

- Read/write capability and one-writer coordination.
- Query, identity and job concurrency limits.
- Per-query timeout, result row/byte limits, memory and spill-disk limits.
- Non-root, read-only-root, no-new-privileges workload settings.
- Landlock access restricted to the DuckDB binary, packaged extensions, system
  libraries, DNS/TLS files and the spill tree.
- No runtime extension install/load path; `INSTALL` and `LOAD` are rejected for
  client and job SQL.
- Remote functions and URLs are unavailable to ordinary client queries.
- Trusted connector jobs use fixed SQL shapes and explicit allowed hosts.
- Endpoint egress is restricted to DNS, same-namespace workloads and exact
  addresses resolved from the declared catalog/storage targets.
- Job runners have a separate policy allowing their selected endpoint and DNS.
- Tokens and provider Secrets are mounted read-only; audit events contain
  hashed actor and SQL fingerprints, not SQL, parameters or result data.
- Errors redact quoted values, credential assignments and connection URLs.

The endpoint Service is cluster-internal. Configure TLS before forwarding the
PostgreSQL-compatible endpoint through a gateway or Ingress.

## Trust assumptions

- Your CNI enforces Kubernetes `NetworkPolicy`.
- The endpoint namespace is a shared trust boundary. Same-namespace service
  access remains available for catalogs, object-storage gateways and jobs.
- A catalog/storage Service and its endpoint addresses are operator-trusted.
- DNS records for declared external storage targets are operator-controlled.
- The provider has correctly declared backend recovery and scoped-credential
  capabilities.
- The runtime image and packaged extensions are trusted supply-chain artifacts.

## Out of scope

- A cluster or namespace administrator can read Secrets, replace workloads or
  alter admission policy.
- The model does not eliminate vulnerabilities in the kernel, container
  runtime, DuckDB or an extension. Keep the published versions current.
- A custom runtime image is not audited by OpenEverest.
- A read-write endpoint is not a multi-tenant VM. Authorized writers share the
  endpoint's table and credential authority.
- The plugin does not own catalog backup, PITR, durable object retention or
  disaster recovery. Those are governed by the DuckLake provider.

## Review trigger

Review this model when adding a connector, adapter, extension-loading path,
client protocol, exposure mode or external destination. Every new
security-sensitive behavior needs a negative test: the forbidden operation must
fail, and the test must fail if the protection is removed.
