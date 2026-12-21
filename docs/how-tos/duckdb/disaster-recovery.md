# Cross-cluster DuckLake disaster recovery

DuckLake recovery restores a **PostgreSQL catalog at a selected recovery
point** and reads it against the same retained Parquet objects. Restoring only
the catalog, copying only the bucket, or relying on a single cluster's
Kubernetes Secrets is incomplete.

This is a two-cluster drill template. It deliberately uses abstract context and
resource names; replace them in a protected local copy. Never put credentials,
cloud project/account IDs, bucket URLs, kubeconfigs, or connection Secret data
in the evidence.

## Supported recovery boundary

Use this runbook only for the stack and storage backends in the
[compatibility policy](compatibility-upgrades-rollback.md). The current
contract requires:

- the catalog to use an OpenEverest PostgreSQL `Instance`, not a direct
  `catalog.cluster` reference;
- its BackupClass to advertise `supportsImport: true`; the Phase 3
  CloudNativePG `cnpg-barman-plugin` release implements this by discovering
  completed Barman base backups from the destination BackupStorage;
- a successful full catalog Backup and a contiguous PITR window for the chosen
  point;
- every Parquet object referenced by that window to remain available in the
  original prefix;
- a verified retained-object backend and compatible lifecycle/retention
  attestation;
- a destination `BackupStorage` that can read the same backup stream without
  granting write access to recovery jobs.

Object versioning is not a DuckLake rollback API. The runbook does not promise
arbitrary restoration of deleted or overwritten objects.

## Variables

Use contexts that do not reveal provider account or cluster identifiers:

```sh
export SOURCE_CONTEXT="ctx-source"
export RECOVERY_CONTEXT="ctx-recovery"
export NAMESPACE="lakehouse-drill"
export LAKEHOUSE="analytics"
export CATALOG="analytics-catalog"
export CATALOG_BACKUP_STORAGE="catalog-pitr"
export CATALOG_BACKUP_CLASS="cnpg-barman-plugin"
export LAKE_BACKUP="ducklake-before-drill"
export IMPORT="dr-catalog-import"
export RECOVERED_CATALOG="analytics-catalog-recovered"
export RECOVERED_LAKE="analytics-recovered"
export SOURCE_ENDPOINT="analytics-read"
export RECOVERED_ENDPOINT="analytics-recovered-read"
export SOURCE_ENDPOINT_HOST="analytics-read-duckdb"
export RECOVERED_ENDPOINT_HOST="analytics-recovered-read-duckdb"
export RECOVERY_TIME="2026-12-18T12:30:00Z"
```

Record the provider and plugin chart versions separately. Do not export Secret
values through the shell.

## 1. Validate the source

On both clusters, use only the selected context and namespace:

```sh
kubectl --context "$SOURCE_CONTEXT" get providers -A
kubectl --context "$SOURCE_CONTEXT" get instance "$LAKEHOUSE" "$CATALOG" \
  -n "$NAMESPACE" -o wide
kubectl --context "$SOURCE_CONTEXT" get instance "$CATALOG" -n "$NAMESPACE" \
  -o json | jq '{
    ready: .status.conditions[]? | select(.type=="Ready"),
    backup: .status.backup
  }'
```

Confirm:

- `$CATALOG_BACKUP_STORAGE` is PITR-enabled on `$CATALOG`;
- its `oldest` and `latest` timestamps contain `$RECOVERY_TIME`;
- `$LAKEHOUSE` reports `recoveryState=configured` and retained-object recovery;
- the lake, catalog, provider, and plugin all report `Ready`;
- the storage's verified backend release and recovery attestation match the
  published policy.

Query a table owned by the drill with an expected row count and checksum. The
following Job sends an application-owned read-only SQL expression through the
existing DuckDB endpoint and prints only a digest. Set `PROBE_SQL` to a query
that returns one stable JSON-serializable row; the endpoint token remains in
the endpoint-owned Secret and is not copied into the manifest:

```yaml title="ducklake-read-probe.yaml"
apiVersion: batch/v1
kind: Job
metadata:
  name: ducklake-read-probe
  namespace: lakehouse-drill
spec:
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: probe
          image: python:3.13-alpine
          env:
            - name: TOKEN
              valueFrom:
                secretKeyRef:
                  name: analytics-read-duckdb-auth
                  key: token
            - name: ENDPOINT
              value: http://analytics-read-duckdb:8080
            - name: PROBE_SQL
              value: "SELECT count(*) AS row_count, count(DISTINCT id) AS distinct_ids, coalesce(sum(hash(CAST(value AS VARCHAR))), 0) AS checksum FROM application_probe"
            - name: EXPECTED_RESULT_SHA256
              value: "replace-with-application-owned-sha256"
          command: ["python", "-c"]
          args:
            - |
              import hashlib, json, os, urllib.request
              request = urllib.request.Request(
                  os.environ["ENDPOINT"] + "/api/v1/query",
                  data=json.dumps({"sql": os.environ["PROBE_SQL"]}).encode(),
                  headers={
                      "Authorization": "Bearer " + os.environ["TOKEN"],
                      "Content-Type": "application/json",
                  },
              )
              with urllib.request.urlopen(request) as response:
                  result = json.load(response)
              encoded = json.dumps(result["rows"], sort_keys=True).encode()
              result_sha256 = hashlib.sha256(encoded).hexdigest()
              print("rowCount=" + str(result["rowCount"]))
              print("resultSha256=" + result_sha256)
              if result_sha256 != os.environ["EXPECTED_RESULT_SHA256"]:
                  raise SystemExit("probe result digest mismatch")
```

```sh
kubectl --context "$SOURCE_CONTEXT" apply -f ducklake-read-probe.yaml
kubectl --context "$SOURCE_CONTEXT" wait job/ducklake-read-probe \
  -n "$NAMESPACE" --for=condition=complete --timeout=3m
kubectl --context "$SOURCE_CONTEXT" logs job/ducklake-read-probe -n "$NAMESPACE"
```

The `DuckDBEndpoint` resource name and its Service name are different. The
plugin's `0.1.4` default is `<endpoint>-duckdb`. For another release, read
`.status.endpoint` from the endpoint object and use that exact host instead of
assuming the resource name:

```sh
kubectl --context "$SOURCE_CONTEXT" get duckdbendpoint "$SOURCE_ENDPOINT" \
  -n "$NAMESPACE" -o jsonpath='{.status.endpoint}{"\n"}'
```

## 2. Create and retain a recovery point

Create a DuckLake Backup. The provider creates and tracks the delegated
PostgreSQL catalog backup while retaining the DuckLake objects:

```yaml title="ducklake-backup.yaml"
apiVersion: backup.openeverest.io/v1alpha1
kind: Backup
metadata:
  name: ducklake-before-drill
  namespace: lakehouse-drill
spec:
  origin:
    type: Instance
    instanceRef:
      name: analytics
  classRef:
    name: ducklake
  storageRef:
    name: catalog-pitr
  deletionPolicy: Retain
```

```sh
kubectl --context "$SOURCE_CONTEXT" apply -f ducklake-backup.yaml
until [ "$(kubectl --context "$SOURCE_CONTEXT" get backup "$LAKE_BACKUP" \
  -n "$NAMESPACE" -o jsonpath='{.status.state}')" = Succeeded ]; do
  state="$(kubectl --context "$SOURCE_CONTEXT" get backup "$LAKE_BACKUP" \
    -n "$NAMESPACE" -o jsonpath='{.status.state}')"
  case "$state" in Failed|Deleting) echo "backup failed: $state" >&2; exit 1;; esac
  sleep 10
done

kubectl --context "$SOURCE_CONTEXT" get backup "$LAKE_BACKUP" -n "$NAMESPACE" \
  -o json | jq '{state: .status.state,
    catalogBackup: .status.operatorBackupRef.name,
    startedAt: .status.startedAt, completedAt: .status.completedAt}'
```

For an exact PITR exercise, first seed a new source-side Instance to
`$RECOVERY_TIME` using the catalog provider's supported `PointInTime` flow.
Then create and retain another DuckLake Backup of that restored Instance. This
full backup becomes a transportable checkpoint for the destination. A disaster
exercise must not wait until a source outage to create this checkpoint. State
the checkpoint cadence as part of the RPO.

## 3. Preserve non-secret recovery metadata

The recovery manifest contains resource topology, names, prefix, and version
data. It does not contain the connection Secret's credentials, but it is still
operational metadata and must be access controlled.

```sh
kubectl --context "$SOURCE_CONTEXT" get secret \
  "${LAKE_BACKUP}-ducklake-recovery" -n "$NAMESPACE" \
  -o jsonpath='{.data.manifest\.json}' | base64 -d \
  | jq '{
      sourceInstance, catalogInstance, database, role, metadataSchema,
      storageName, prefix, storageBackend, storageBackendVersion,
      storageRecovery, componentVersion, componentImage, catalogBackup,
      catalogDataSource, catalogSpec
    }' > ducklake-recovery-summary.json
```

Copy the summary through the organization's approved artifact channel. The
file must not be committed to a repository. Do not export or copy the
Kubernetes connection, password, token, or cloud credential Secrets.

## 4. Import the catalog backup in the recovery cluster

Install the same OpenEverest, catalog provider, DuckLake provider, and backup
class versions as the source. Configure a destination-only `BackupStorage` with
the same logical name and read/restore permissions for the source catalog
archive:

The CloudNativePG provider used by the release drill registers
`cnpg-barman-plugin`. Confirm the accepted class with `kubectl get backupclass`
before changing a production name.

```yaml title="catalog-backup-import.yaml"
apiVersion: backup.openeverest.io/v1alpha1
kind: BackupImport
metadata:
  name: dr-catalog-import
  namespace: lakehouse-drill
spec:
  classRef:
    name: cnpg-barman-plugin
  storageRef:
    name: catalog-pitr
```

```sh
kubectl --context "$RECOVERY_CONTEXT" apply -f catalog-backup-import.yaml
kubectl --context "$RECOVERY_CONTEXT" wait backupimport/"$IMPORT" \
  -n "$NAMESPACE" --for=jsonpath='{.status.state}'=Succeeded --timeout=15m
kubectl --context "$RECOVERY_CONTEXT" get backups -n "$NAMESPACE" \
  -o custom-columns=NAME:.metadata.name,STATE:.status.state,CLASS:.spec.classRef.name
```

Select the imported Backup that matches the source delegated catalog backup's
identity and completion time. Do not select by recency alone.

## 5. Restore the catalog and reattach the lake

Create a new catalog Instance from the imported Backup. Start with the source
catalog spec captured from the recovery manifest and change only:

- `metadata.name` to `$RECOVERED_CATALOG`;
- `spec.dataSource` to `type: Backup` and the selected imported Backup;
- any target-only scheduling or resource values;

Do **not** change the source provider, database, role, metadata schema, or
component format.

```sh
jq --arg name "$RECOVERED_CATALOG" \
  --arg namespace "$NAMESPACE" \
  --arg backup "IMPORTED_CATALOG_BACKUP" \
  '{
    apiVersion: "core.openeverest.io/v1alpha1",
    kind: "Instance",
    metadata: {name: $name, namespace: $namespace},
    spec: (.catalogSpec + {
      dataSource: {
        type: "Backup",
        backup: {backupRef: {name: $backup}}
      }
    })
  }' ducklake-recovery-summary.json > recovered-catalog-instance.json

kubectl --context "$RECOVERY_CONTEXT" apply -f recovered-catalog-instance.json
kubectl --context "$RECOVERY_CONTEXT" wait instance/"$RECOVERED_CATALOG" \
  -n "$NAMESPACE" --for=condition=Ready --timeout=30m
```

Create a new DuckLake Instance named `$RECOVERED_LAKE` from the source lake
spec. Set its catalog `instanceRef` to `$RECOVERED_CATALOG`, retain the original
`prefix`, `database`, `role`, `metadataSchema`, storage reference, and DuckDB
`1.5.6`, and keep `retainData: true`. Replace only a source
`storage.credentialSecretRef`, if present, with the destination-only Secret
name; never copy the source Secret. Its first attachment must point to the
retained object prefix, not an empty generated prefix.

Generate the target manifest from the source non-secret spec:

```sh
kubectl --context "$SOURCE_CONTEXT" get instance "$LAKEHOUSE" \
  -n "$NAMESPACE" -o json |
  jq --arg name "$RECOVERED_LAKE" \
     --arg namespace "$NAMESPACE" \
     --arg catalog "$RECOVERED_CATALOG" \
     --arg prefix "$(jq -r .prefix ducklake-recovery-summary.json)" \
     --arg metadataSchema "$(jq -r .metadataSchema ducklake-recovery-summary.json)" \
     --arg database "$(jq -r .database ducklake-recovery-summary.json)" \
     --arg role "$(jq -r .role ducklake-recovery-summary.json)" \
     '{
       apiVersion,
       kind,
       metadata: {name: $name, namespace: $namespace},
       spec: (.spec
         | del(.dataSource)
         | .parameters.catalog.instanceRef = $catalog
         | .parameters.catalog.database = $database
         | .parameters.catalog.role = $role
         | .parameters.prefix = $prefix
         | .parameters.metadataSchema = $metadataSchema
         | .parameters.retainData = true
         | .components.lakehouse.version = "1.5.6")
     }' > recovered-lake-instance.json

kubectl --context "$RECOVERY_CONTEXT" apply -f recovered-lake-instance.json
```

After it becomes `Ready`, create a matching read-only endpoint from its
connection Secret:

```sh
kubectl --context "$RECOVERY_CONTEXT" get instance "$RECOVERED_LAKE" \
  -n "$NAMESPACE" -w
RECOVERED_CONNECTION_SECRET="$(
  kubectl --context "$RECOVERY_CONTEXT" get instance "$RECOVERED_LAKE" \
    -n "$NAMESPACE" -o jsonpath='{.status.connectionSecretRef.name}'
)"
cat <<YAML | kubectl --context "$RECOVERY_CONTEXT" apply -f -
apiVersion: duckdb.openeverest.io/v1alpha1
kind: DuckDBEndpoint
metadata:
  name: $RECOVERED_ENDPOINT
  namespace: $NAMESPACE
spec:
  target:
    adapter: ducklake
    connectionSecretRef:
      name: $RECOVERED_CONNECTION_SECRET
  accessMode: ReadOnly
  replicas: 1
YAML

kubectl --context "$RECOVERY_CONTEXT" get instance "$RECOVERED_LAKE" \
  -n "$NAMESPACE" -o jsonpath='{.status.conditions}' | jq
kubectl --context "$RECOVERY_CONTEXT" get duckdbendpoint "$RECOVERED_ENDPOINT" \
  -n "$NAMESPACE" -w
```

Keep the recovered Instance read-only until validation and failover approval
are complete.

## 6. Pass the recovery test

All of the following must pass:

1. The recovered catalog Instance is `Ready` and its restore completed from
   the expected imported catalog Backup.
2. The recovered DuckLake Instance is `Ready`, uses DuckDB `1.5.6`, contract
   `v1`, the expected metadata schema, and the retained source prefix.
3. The read-only endpoint returns the application-owned probe table's expected
   row count, checksum, and last committed transaction marker at or before the
   stated recovery point.
4. A catalog query can enumerate every expected table. Every sampled Parquet
   path referenced by the catalog is readable.
5. No recovery command created, replaced, deleted, or expired an object in the
   retained prefix.
6. The evidence identifies the source and recovery contexts only by abstract
   aliases and contains no credentials, endpoints, account/project/tenant
   identifiers, raw query results, or connection data.
7. The measured recovery time and data loss match the documented RTO/RPO.

If any criterion fails, mark the drill **failed**. Do not publish a successful
DR capability based on Kubernetes readiness alone.

## Evidence record

Store one record per run with hashes and status, for example:

```json
{
  "schema": "openeverest-ducklake-cross-cluster-dr/v1",
  "result": "success",
  "executedAt": "RFC3339",
  "sourceContextAlias": "ctx-source",
  "recoveryContextAlias": "ctx-recovery",
  "openEverestVersion": "exact version",
  "providerVersion": "exact version",
  "pluginVersion": "exact version",
  "duckdbVersion": "1.5.6",
  "catalogBackupClass": "logical name",
  "storageBackend": "backend name",
  "storageBackendVersion": "exact version",
  "sourcePitrWindow": {
    "oldest": "RFC3339",
    "latest": "RFC3339"
  },
  "recoveryPoint": "RFC3339",
  "importedBackupDigest": "sha256:...",
  "verification": {
    "expectedTables": 0,
    "observedTables": 0,
    "expectedRows": 0,
    "observedRows": 0,
    "applicationChecksum": "sha256:...",
    "retainedObjectRead": "passed"
  },
  "timing": {
    "startedAt": "RFC3339",
    "readyAt": "RFC3339",
    "rtoSeconds": 0,
    "rpoSeconds": 0
  },
  "artifactHashes": {
    "runbook": "sha256:...",
    "sanitizedManifests": "sha256:..."
  }
}
```

Evidence is valid only when:

- every exact version is immutable and matches a published compatibility row;
- the source and recovery contexts are independent Kubernetes clusters;
- the imported Backup was created from the same retained catalog stream;
- the object set was not copied or generated as a substitute after the
  incident;
- checks are reproducible from the recorded, sanitized manifests;
- a reviewer can independently verify the query, object-read, RTO, and RPO
  results;
- the record is reviewed and rerun after any change to provider, plugin,
  DuckDB, catalog provider, storage backend, or storage policy.

Keep failed evidence. It is the input to remediation and prevents an
unsupported recovery path from being advertised.

