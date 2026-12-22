# Recover a DuckLake in another cluster

DuckLake recovery restores the catalog and reads it against the same retained
Parquet objects. Restoring only one side is incomplete.

Use this procedure with releases that declare compatible OpenEverest,
DuckLake, catalog-provider, and DuckDB versions. Do not copy a compatibility
row into this runbook. The installed charts and their release metadata are the
source of truth.

## Prerequisites

Before a recovery is needed:

- the catalog is an OpenEverest PostgreSQL `Instance` with backup enabled;
- the catalog `BackupClass` supports import in the recovery cluster;
- the source backup and DuckLake objects use a storage readable from both
  clusters;
- referenced objects are retained for the catalog recovery window;
- the recovery cluster has the same compatible OpenEverest, DuckLake,
  catalog-provider, and DuckDB plugin stack;
- you can create a new catalog Instance and a new DuckLake Instance. In-place
  DuckLake restore is not supported.

Never copy connection Secrets, kubeconfigs, or storage credentials between
clusters. Configure destination-only credentials that can read the required
catalog backup and lake objects.

## 1. Record a recovery point

Create and retain a DuckLake Backup:

```sh
kubectl --context "$SOURCE_CONTEXT" apply -f - <<EOF
apiVersion: backup.openeverest.io/v1alpha1
kind: Backup
metadata:
  name: "$LAKE_BACKUP"
  namespace: "$NAMESPACE"
spec:
  origin:
    type: Instance
    instanceRef:
      name: "$LAKEHOUSE"
  classRef:
    name: "$DUCKLAKE_BACKUP_CLASS"
  storageRef:
    name: "$CATALOG_BACKUP_STORAGE"
  deletionPolicy: Retain
EOF

kubectl --context "$SOURCE_CONTEXT" wait backup/"$LAKE_BACKUP" \
  -n "$NAMESPACE" --for=jsonpath='{.status.state}'=Succeeded --timeout=30m
```

Before failure, record:

- the catalog backup identity and recovery window;
- a known table's row count and checksum;
- the source DuckLake Instance spec;
- the provider recovery summary.

The result must be a usable data check, not only Kubernetes `Ready` state.

## 2. Import the catalog backup

Create a `BackupStorage` in the recovery cluster that points to the catalog
backup archive, then import it with the catalog provider's `BackupClass`:

```sh
cat <<EOF | kubectl --context "$RECOVERY_CONTEXT" apply -f -
apiVersion: backup.openeverest.io/v1alpha1
kind: BackupImport
metadata:
  name: "$IMPORT"
  namespace: "$NAMESPACE"
spec:
  classRef:
    name: "$CATALOG_BACKUP_CLASS"
  storageRef:
    name: "$CATALOG_BACKUP_STORAGE"
EOF

kubectl --context "$RECOVERY_CONTEXT" wait backupimport/"$IMPORT" \
  -n "$NAMESPACE" --for=jsonpath='{.status.state}'=Succeeded --timeout=30m
kubectl --context "$RECOVERY_CONTEXT" get backups -n "$NAMESPACE"
```

Select the imported Backup by its source identity and completion time. Do not
select it by name or recency alone.

## 3. Restore a new catalog Instance

Copy the non-secret source catalog spec into a new Instance. Change only:

- `metadata.name`;
- `spec.dataSource` to reference the imported Backup;
- destination-only placement, credentials, and resource settings.

Keep the catalog database, role, and backup class compatible with the DuckLake
recovery manifest.

```sh
kubectl --context "$RECOVERY_CONTEXT" apply -f recovered-catalog-instance.yaml
kubectl --context "$RECOVERY_CONTEXT" wait instance/"$RECOVERED_CATALOG" \
  -n "$NAMESPACE" --for=condition=Ready --timeout=30m
```

## 4. Restore a new DuckLake Instance

Copy the source DuckLake Instance spec into a new Instance. Preserve its:

- storage prefix and `BackupStorage` identity;
- catalog database, role, and metadata schema;
- connection and component contract;
- retention policy.

Change the catalog reference to `$RECOVERED_CATALOG` and use
destination-managed credentials. Preserve the component version selected by
the compatible provider release; do not hand-edit a version into this
runbook.

```sh
kubectl --context "$RECOVERY_CONTEXT" apply -f recovered-lake-instance.yaml
kubectl --context "$RECOVERY_CONTEXT" wait instance/"$RECOVERED_LAKE" \
  -n "$NAMESPACE" --for=condition=Ready --timeout=30m
```

## 5. Verify data and commit the recovery

Create a read-only DuckDB endpoint for `$RECOVERED_LAKE`. Resolve its Service
host from the endpoint status instead of assuming a fixed Service name:

```sh
kubectl --context "$RECOVERY_CONTEXT" get duckdbendpoint \
  "$RECOVERED_ENDPOINT" -n "$NAMESPACE" \
  -o jsonpath='{.status.endpoint}{"\n"}'
```

Run the same application-owned count and checksum query used on the source.
Also verify that expected tables are enumerable and sampled Parquet objects are
readable.

Pass only when:

- the imported Backup came from the intended catalog backup stream;
- the recovered catalog and DuckLake Instance are Ready;
- row counts and checksums match at the stated recovery point;
- retained objects were read without being copied or rewritten;
- measured RTO and RPO meet the recovery plan.

Keep the recovery read-only until the failover is approved. Store sanitized
evidence containing exact release versions, recovery timestamps, result
digests, RTO, and RPO. Never record credentials, endpoints, account IDs, raw
connection data, or kubeconfigs.
