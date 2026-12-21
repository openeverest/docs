# DuckDB compatibility, upgrades, and rollback

Treat the DuckLake provider, DuckDB plugin, DuckDB/DuckLake component bundle,
and OpenEverest contract as one stack. Upgrading only the chart or only the
query image is not a compatibility test.

## Published compatibility

The following is the complete full-stack pair supported by published
conformance evidence. Do not extrapolate the row to another release:

| OpenEverest | DuckLake provider | DuckDB plugin | DuckDB | DuckLake bundle | Kubernetes | Connection contract |
| --- | --- | --- | --- | --- | --- | --- |
| `2.0.0-alpha.1` | `0.1.2` | `0.1.4` | `1.5.6` | `1.0.0` | `1.32`-`1.37` | `v1` |

The published `2026-12-18` evidence for this row passed all release-conformance
journeys, including a legacy endpoint upgrade, endpoint rollout after upgrade,
controller restart, and catalog PITR restore with a data read. It does **not**
establish older-reader compatibility or every possible upgrade/rollback path.
The plugin runtime accepts only DuckDB `1.5.6`; an image override is not a
supported version.

Storage compatibility is capability-specific, not general S3 compatibility:

- **MinIO `RELEASE.2025-04-22T22-12-26Z`:** verified basic lifecycle,
  path-style HTTPS with custom CA, prefix isolation, concurrent I/O, and the
  tested retained-object recovery flow. Versioning, delete markers, and
  lifecycle-rule safety additionally require the operator attestation described
  by the provider.
- **SeaweedFS:** verified basic lifecycle, prefix isolation, concurrent I/O,
  scoped externally provisioned credentials, and retained-object recovery.
- **Linode Object Storage region `us-ord`:** verified basic TLS path-style lifecycle,
  concurrent reads, and retained-object recovery with DuckDB `1.4.4` and
  `1.5.6`. Prefix-scoped IAM, versioning, delete markers, and lifecycle rules
  remain unknown. Other regions remain unknown.
- AWS S3, Ceph, GCS S3 interoperability, generic `other`, other MinIO releases,
  and object-lock, replication, STS, KMS, and distributed MinIO modes are
  **not certified**.

## Supported format and catalog changes

| Change | Supported form | Unsupported form |
| --- | --- | --- |
| DuckDB component | Keep the component at `1.5.6` and use the released provider/plugin pair above | A different DuckDB binary, extension build, or unlisted component version |
| Existing DuckLake catalog | Read and append ordinary tables, rows, snapshots, and Parquet objects through the provider's connection contract | Manually editing metadata tables, changing `metadataSchema`, moving the catalog/database, or applying an external DuckLake schema migration |
| Catalog identity | Keep the PostgreSQL database, role, metadata schema, storage prefix, and `dataPath` unchanged | Rename, merge, or repoint any identity during an in-place upgrade |
| Connection contract | Add optional `v1` fields; consumers must ignore fields they do not use | Rename or remove `v1` fields, change their meaning, or consume a major contract without an implementation release |
| Parquet and object state | Retain every object referenced by the recoverable catalog window | Delete, expire, transition, compact, or rewrite referenced objects outside a provider operation with a passing recovery test |
| Provider upgrade | A supported release with the same or explicitly migrated bundle; preserve completed initialization Jobs | Re-running initialization with changed catalog/data identity or bypassing the version catalog with an image override |

A new chart release that accepts `1.5.6` does not automatically authorize a
DuckLake catalog-format migration. A format/catalog change is supported only
when release notes and a passing test identify the source version, target
version, catalog schema, object format, operation, and reader version.

For the published pair, the exact supported state transition is:

- reconcile existing endpoint Kubernetes objects with the `0.1.4` plugin
  while the DuckDB target remains `1.5.6`;
- create/read/write ordinary DuckLake data through contract `v1` while the
  catalog and object identities are unchanged;
- restore a `0.1.2` provider catalog backup into a new Instance and read the
  retained data.

No Parquet encoding conversion, storage-prefix migration, or provider
data-model migration is published for this pair. Phase 3 adds one explicit
DuckDB catalog-format transition:

| Source reader/writer | Target reader/writer | Required transition | Verified rollback |
| --- | --- | --- | --- |
| DuckDB `1.4.4`, catalog schema `0.3` | DuckDB `1.5.6`, catalog schema `1.0` | Attach with `AUTOMATIC_MIGRATION=true` after a successful pre-upgrade catalog Backup; preserve the object prefix | Restore the pre-migration catalog into a new database/Instance and read the original data with `1.4.4` |

The forward migration is not a direct-downgrade guarantee. A `1.4.4` reader
does not accept catalog schema `1.0`. Rollback means restoring the pre-migration
catalog snapshot and retaining all objects referenced by it; rows written after
that snapshot are outside the rollback point.

## Prechecks

Run these checks before an upgrade or rollback:

1. Record the Provider, plugin chart, OpenEverest, Kubernetes, DuckDB, component
   bundle, connection-contract version, storage backend, and exact backend
   version.
2. Confirm this exact combination appears in the published compatibility row.
   Stop if it does not.
3. Confirm every affected Instance and endpoint is `Ready`, has no pending
   initialization/recovery operation, and has no active jobs or writers.
4. Confirm the provider connection Secret reports `contractVersion=v1` and
   `duckdbVersion=1.5.6`. Record the Secret's `revision` without recording
   credential values.
5. For recovery, confirm `recoveryState=configured`, the catalog PITR window
   contains the recovery point, and the storage recovery capability is
   `verified`. A direct `catalog.cluster` reference is not recoverable through
   this contract.
6. Verify an application-owned query over a known table and row. Instance
   `Ready` alone is not a data check.

Useful read-only inventory commands are:

```sh
kubectl get providers -A
kubectl get instance,backup,restore,duckdbendpoint,duckdbjob -n "$NAMESPACE"
kubectl get instance "$LAKEHOUSE" -n "$NAMESPACE" \
  -o jsonpath='{.status.backup}{"\n"}'
kubectl get secret "$CONNECTION_SECRET" -n "$NAMESPACE" -o json |
  jq '{contractVersion: (.data.contractVersion | @base64d),
       duckdbVersion: (.data.duckdbVersion | @base64d),
       revision: (.data.revision | @base64d),
       recoveryState: ((.data.recoveryState // "") | @base64d)}'
```

Do not print, save, or attach the full connection Secret; it contains catalog
and object-storage credentials.

## Mandatory backup

Before changing provider/plugin artifacts:

1. Quiesce new writes and let current jobs finish or be canceled.
2. Create a DuckLake `Backup` with `deletionPolicy: Retain`.
3. Wait for the Backup to reach `Succeeded`.
4. Verify its delegated catalog Backup also reached `Succeeded`.
5. Confirm the provider recovery manifest and selected PITR window are still
   present.
6. Run and retain an application query result showing a known row count and
   check value.

See [Restore from a backup](../general/restore-from-backup.md) for the generic
OpenEverest workflow and [Cross-cluster DuckLake disaster
recovery](disaster-recovery.md) for retained-object and recovery evidence.

## Forward upgrade

Use the extension chart command published for the target release. Keep chart
and image tags immutable; prefer image digests when the release provides them.

1. Complete the prechecks and retained backup.
2. Upgrade the DuckLake provider first. Wait for its Deployment and provider
   registration to become Ready.
3. Verify existing DuckLake Instances reconcile without changing database,
   role, schema, prefix, or DuckDB version.
4. Upgrade the DuckDB plugin. Wait for the chart's CRD upgrade hook, controller,
   and backend to become Ready.
5. Confirm each endpoint rolls to a new Pod and reports the current observed
   generation. Existing custom resources must remain readable.
6. Run a read-only query, then a controlled write only when the endpoint is
   intentionally `ReadWrite`.
7. Create a new retained Backup and repeat the application data check.
8. Only then allow normal traffic and retain the upgrade evidence.

Stop on an unsupported DuckDB version, connection-contract major change,
initialization failure, changed catalog identity, unreadable table, or missing
object. Do not continue by overriding the image.

The forward result currently published is a legacy endpoint object upgrading to
the `0.1.4` plugin and remaining usable. It is not a blanket upgrade guarantee
from every `0.1.x` provider/plugin combination.

## Rollback limits

Chart rollback is not evidence of data-format compatibility:

- Roll back only while the catalog, Parquet objects, connection contract major,
  and DuckDB version are unchanged and the source and target releases are in
  the published rollback evidence for that path.
- Restore an old chart into a test environment first; never mix old and new
  writers during the test.
- After a catalog migration, direct rollback of the reader is unsupported.
  Restore the pre-upgrade catalog into a **new** Instance and attach it to the
  retained pre-change object set.
- Use a new-Instance restore for DuckLake; in-place DuckLake restore is
  unsupported because independent DuckDB consumers cannot be quiesced safely.
- Recreate endpoints from supported CRs after restore. Do not hand-copy status,
  controller Secrets, Pod identities, or endpoint tokens between clusters.

The Phase 3 evidence supports the named `1.4.4` → `1.5.6` snapshot rollback
path above. Other reader downgrades, DuckLake catalog changes, and
provider/plugin chart rollback paths remain unverified and must use a retained
pre-change Backup rather than an inferred compatibility claim.

Do not claim that old readers can open the migrated catalog. The evidence
proves a forward read/write migration followed by a new-Instance read from the
pre-migration catalog snapshot. A forward read of old data alone is not old
reader evidence.

