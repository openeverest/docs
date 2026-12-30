# DuckDB and DuckLake quickstart

Use DuckLake for durable table state and DuckDB for query compute. OpenEverest
keeps them as separate extensions: the DuckLake provider owns the PostgreSQL
catalog and Parquet data in object storage, while the DuckDB plugin owns
endpoints, jobs and the SQL Explorer.

:::warning[Alpha]

The DuckDB and DuckLake stack is still alpha. Check the compatibility shown in
the Plugin Hub before installation. Production-readiness and backend
certification are limited to the versions listed in the provider repositories.

:::

## Prerequisites

Before installing the stack, have:

- a working OpenEverest cluster and a namespace where you will create the
  lakehouse;
- a PostgreSQL catalog source, either a compatible OpenEverest PostgreSQL
  Instance or an existing CloudNativePG Cluster;
- an S3-compatible [backup storage](../../backups_and_restore/backup_storage.md)
  in the lakehouse namespace.

For S3, reuse a storage you already manage or provision one first. Give
OpenEverest a dedicated bucket or prefix and credentials scoped to that prefix.
Generic S3 compatibility is not a certification: check the DuckLake provider's
support matrix before choosing a backend.

## 1. Install the extensions

1. Open **Plugin Hub** in OpenEverest.
2. Open **DuckLake** and review its prerequisites and compatibility.
3. Copy the chart command shown by the Hub and install the provider into
   `openeverest-system` (`everest-system` for an installation upgraded from
   OpenEverest 1.x).
4. Wait for the provider to register:

   ```sh
   kubectl get providers
   ```

5. Repeat for **DuckDB**. The plugin chart must also install into
   `openeverest-system`.

If a provider or plugin is not ready, stop before creating an Instance and
inspect its pod and events. An installed Helm release alone does not mean the
extension is compatible with your OpenEverest version.

```sh
kubectl get pods -n openeverest-system
kubectl get events -n openeverest-system --sort-by=.lastTimestamp
```

## 2. Create a DuckLake Instance

1. Open **Instances** and click **Create**.
2. Select **DuckLake**.
3. Select or enter the catalog source:
   - an OpenEverest PostgreSQL **Instance**, or
   - an existing CloudNativePG **Cluster**.
4. Select the `BackupStorage` in the same namespace and review its backend and
   credential class.
5. Review the generated database, role and storage prefix, then create the
   Instance.

Wait for the Instance to become **Ready**. The DuckLake provider creates the
database and role for the catalog and binds the selected object-store path.

## 3. Run the first query

1. Open the DuckLake Instance and select **DuckDB Explorer**.
2. Start a read-only endpoint, then run a query:

   ```sql
   SELECT 'OpenEverest DuckLake is ready' AS message;
   ```

3. Import a local Parquet, CSV or JSON file, or use the PostgreSQL import flow.
4. Run a query against the imported table and verify that the returned data is
   what you expected.

DuckDB query and job operations are bounded by endpoint quotas. A rejected or
canceled query should be retried after the earlier operation completes or the
limit is adjusted.

## 4. Connect an application

The Explorer provides connection details for the endpoint. Use a scoped
endpoint token or the PostgreSQL wire endpoint as supported by the installed
plugin version. Store tokens in a Secret in the client environment; never put
them in source control or browser-visible configuration.

For a client outside the cluster, configure TLS and Ingress before exposing the
endpoint. Do not publish an unencrypted endpoint.

## Troubleshooting

- **DuckLake is listed but the provider is not Ready:** check OpenEverest
  compatibility first, then provider pods and events.
- **Instance cannot create its catalog:** verify the PostgreSQL Instance or
  CloudNativePG Cluster exists in the referenced scope and its credentials are
  accessible.
- **Instance cannot reach storage:** verify the `BackupStorage` endpoint,
  bucket, TLS, region and scoped credentials. Confirm the backend has a
  verified DuckLake capability.
- **Explorer cannot connect:** verify the endpoint is active and its grants and
  token are valid.
- **A query times out or is rejected:** reduce the query, retry after active
  work completes, or change the endpoint quota intentionally.

## Next steps

- [Cross-cluster disaster recovery](disaster-recovery.md)
- [Backup and restore](../general/restore-from-backup.md)
- [RBAC](../../administer/rbac.md)
- [Secrets and credentials](../../security/secrets.md)
- [Plugin Hub](../../extend/hub.md)
