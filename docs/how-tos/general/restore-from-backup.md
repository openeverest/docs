# Restore from a backup

Choose between two restore targets:

- **Existing Instance:** replaces the Instance's current data and makes it
  unavailable while the restore runs.
- **New Instance:** restores alongside the source Instance and leaves the source
  untouched. Prefer this for recovery validation, testing, or side-by-side
  analysis.

Only a Backup in `Succeeded` state can be restored.

## Prerequisites

You need:

- a successful storage-backed or supported snapshot Backup;
- a provider and BackupClass that support restore for the Backup;
- the BackupStorage in the same namespace when the Backup uses object storage;
- permission to read the Backup and restore or create the target Instance;
- an application-level check that proves the restored data is correct.

Verify the source Backup:

```sh
kubectl get backup orders-db-before-migration -n demo -o json \
  | jq '{state: .status.state, path: .status.path,
         sourceMetadata: .status.sourceMetadata}'
```

Do not treat `Succeeded` alone as a recovery test. Restore into a separate
Instance regularly and query known application data.

## Restore into a new Instance

Creating a new Instance leaves the source untouched. The new Instance must use
the source Backup's provider and must register the BackupStorage that holds the
backup.

### With kubectl

The following CloudNativePG example creates a single PostgreSQL member from an
existing Backup:

```yaml title="orders-db-restored.yaml"
apiVersion: core.openeverest.io/v1alpha1
kind: Instance
metadata:
  name: orders-db-restored
  namespace: demo
spec:
  providerRef:
    name: provider-cloudnative-pg
  topology:
    type: replicaSet
  components:
    engine:
      type: postgresql
      replicas: 1
      resources:
        requests:
          cpu: 500m
          memory: 1Gi
        limits:
          cpu: "1"
          memory: 1Gi
      storage:
        size: 10Gi
  backup:
    enabled: true
    classRef:
      name: cnpg-barman-plugin
    storages:
      - storageRef:
          name: s3-backups
  dataSource:
    type: Backup
    backup:
      backupRef:
        name: orders-db-before-migration
```

Apply it:

```sh
kubectl apply -f orders-db-restored.yaml
```

The target uses the provider's current default version unless the restore or
application requires a specific compatible version. The provider can reject
a target version that is not compatible with the Backup's metadata.

### With the UI

1. Open the source Instance and select **Actions** > **Create DB from a
   backup**.
2. Select **From a backup** and choose the Backup.
3. Review the pre-filled provider, topology, and components.
4. Change the Instance name and select the target resource values.
5. Click **Create**.

### Follow the restore

Watch the new Instance:

```sh
kubectl get instance orders-db-restored -n demo -w
kubectl get restore -n demo -w
```

The generated Restore is owned by the new Instance. During bootstrap the
Instance reports `Restoring`; it becomes `Ready` only after the provider
finishes recovery.

Inspect the data-source conditions if it does not converge:

```sh
kubectl get instance orders-db-restored -n demo -o json \
  | jq '.status.conditions[]
      | select(.type == "DataSourceReady" or .type == "Restoring"
                or .type == "Ready")'
kubectl get restore -n demo
kubectl describe restore orders-db-restored-datasource -n demo
```

Restore errors can be specific to the provider. For object-storage restores,
inspect the provider's bootstrap container logs when `DataSourceReady`
reports an unrecoverable failure. A missing required WAL segment, invalid
credentials, or an endpoint that cannot serve the recorded backup path must
be fixed in the source storage or backup process before retrying.

If the restore reports a missing WAL segment, also check that the source
Instance has completed its continuous archive for the backup window. A base
backup can report `Succeeded` before a just-created, non-final WAL segment is
available in a lagging or eventually consistent archive. Wait for the
provider's archive status and the required objects to become visible, then
recreate or retry the failed restore according to the provider's workflow.

## Verify the restored data

An Instance `Ready` state proves that the provider completed bootstrap; it
does not prove that the expected application data exists.

For the PostgreSQL example, query a known row through the restored Instance's
connection Secret:

```yaml title="verify-restored-data.yaml"
apiVersion: batch/v1
kind: Job
metadata:
  name: verify-restored-data
  namespace: demo
spec:
  activeDeadlineSeconds: 120
  backoffLimit: 0
  ttlSecondsAfterFinished: 300
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: psql
          image: postgres:18
          env:
            - name: URI
              valueFrom:
                secretKeyRef:
                  name: orders-db-restored-conn
                  key: uri
          command: ["sh", "-ec"]
          args:
            - >-
              exec psql "$URI" -v ON_ERROR_STOP=1 -Atc
              "SELECT value FROM backup_probe WHERE id = 1;"
```

```sh
kubectl apply -f verify-restored-data.yaml
kubectl wait --for=condition=complete \
  job/verify-restored-data -n demo --timeout=3m
kubectl logs job/verify-restored-data -n demo
```

Use an application-owned verification query and expected value. Check the
restored database and row, not only the server version.

## Restore into an existing Instance

:::warning

A restore into an existing Instance replaces all current data, and the Instance
is unavailable while it runs. Verify that the selected Backup is the intended
recovery point and take a new backup of the current state if it may be needed.

:::

### With the UI

1. Open the target Instance and select **Actions** > **Restore from a
   backup**.
2. Select the Backup and confirm.
3. Follow the **Restores** tab until the restore succeeds.

### With kubectl

Create a `Restore` that names the target and the source Backup:

```yaml
apiVersion: backup.openeverest.io/v1alpha1
kind: Restore
metadata:
  name: orders-db-restore-1
  namespace: demo
spec:
  instanceRef:
    name: orders-db
  dataSource:
    type: Backup
    backup:
      backupRef:
        name: orders-db-before-migration
```

```sh
kubectl apply -f orders-db-restore-1.yaml
kubectl get restore orders-db-restore-1 -n demo -w
```

After the Restore reaches `Succeeded`, wait for the target Instance to return
to `Ready`, then run the same application-level verification used for a new
Instance.

## Restore to a point in time

Point-in-time recovery requires the provider and BackupClass to support PITR,
the source storage to have PITR enabled, and the selected time to be inside
the reported recovery window.

```yaml
spec:
  dataSource:
    type: PointInTime
    pointInTime:
      source:
        storageRef:
          name: s3-backups
      recoveryTarget: date
      date: "<ISO-8601 recovery time>"
```

See [Point-in-time recovery](../../backups_and_restore/pitr.md) for the
configuration and provider-specific support checks.

## Import a Backup from storage

If a Backup exists in a bucket but OpenEverest no longer has its Backup
resource, use **Import database** in the UI:

1. Select the namespace, BackupStorage, BackupClass, and provider.
2. Scan the storage.
3. Select the discovered Backup.
4. Review the new Instance configuration and create it.

The BackupStorage must point to the bucket that contains the backup, and the
BackupClass must support import. Imports and cross-cluster restore also require
the appropriate read and restore permissions.

## Next steps

- [Create a backup](../../backups_and_restore/create_backups.md)
- [Connect to an instance](connect-to-instance.md)
- [Backup storage](../../backups_and_restore/backup_storage.md)
- [Backups and restores reference](../../crd/backups.md)
