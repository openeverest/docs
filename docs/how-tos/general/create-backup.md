# Create a backup

Create one on-demand backup of a running instance and verify that it is usable
for restore. The procedure is provider-independent; the installed provider
determines the BackupClass, target types, and any technology-specific
parameters.

## Prerequisites

You need:

- an Instance in **Ready** state;
- a provider and a BackupClass that support the selected target;
- a [BackupStorage](../../backups_and_restore/backup_storage.md) in the
  Instance's namespace for storage-backed backups;
- a CSI snapshot implementation and a snapshot-capable BackupClass for volume snapshot backups.

List the installed classes:

```sh
kubectl get backupclasses
kubectl get backupclass <class-name> -o yaml
```

The BackupClass lists supported providers and target types. The BackupStorage
reports which BackupClasses are compatible with it:

```sh
kubectl get backupstorage s3-backups -n demo -o json \
  | jq '.status.backupClasses[]'
```

Do not create a backup until both the storage's `Accepted` condition and the
selected class's compatibility are valid.

## 1. Configure backups on the Instance

Storage-backed backups are configured in `spec.backup`. Use the BackupClass
and BackupStorage that match the Instance's provider:

```yaml title="orders-db-backup.yaml"
apiVersion: core.openeverest.io/v1alpha1
kind: Instance
metadata:
  name: orders-db
  namespace: demo
spec:
  providerRef:
    name: provider-cloudnative-pg
  backup:
    enabled: true
    classRef:
      name: cnpg-barman-plugin
    storages:
      - storageRef:
          name: s3-backups
```

Apply the patch:

```sh
kubectl patch instance orders-db -n demo --type=merge \
  -p '{"spec":{"backup":{"enabled":true,"classRef":{"name":"cnpg-barman-plugin"},"storages":[{"storageRef":{"name":"s3-backups"}}]}}}'
```

Wait for the provider to apply the configuration:

```sh
kubectl get instance orders-db -n demo -o json \
  | jq '.status.conditions[]
      | select(.type == "BackupConfigured" or .type == "Ready")'
```

`BackupConfigured=True` confirms that the provider accepted the selected
storage. If configuration adds a plugin or sidecar, wait for the Instance to
return to `Ready` before creating the on-demand backup.

## 2. Create an on-demand backup

Create a `Backup` that names the Instance, class, and storage:

```yaml title="orders-db-before-migration.yaml"
apiVersion: backup.openeverest.io/v1alpha1
kind: Backup
metadata:
  name: orders-db-before-migration
  namespace: demo
spec:
  origin:
    type: Instance
    instanceRef:
      name: orders-db
  classRef:
    name: cnpg-barman-plugin
  storageRef:
    name: s3-backups
```

```sh
kubectl apply -f orders-db-before-migration.yaml
```

## 3. Verify the backup

Watch the state:

```sh
kubectl get backup orders-db-before-migration -n demo -w
```

Only `Succeeded` backups are usable for restore. Inspect the state, message,
storage path, and source metadata:

```sh
kubectl get backup orders-db-before-migration -n demo -o json \
  | jq '{state: .status.state, message: .status.message,
         path: .status.path, sourceMetadata: .status.sourceMetadata}'
```

If the state becomes `Failed` or `Error`, inspect the `Backup`, the Instance,
and the provider logs before retrying:

```sh
kubectl describe backup orders-db-before-migration -n demo
kubectl describe instance orders-db -n demo
```

Do not create a backup while the provider is still rolling a backup plugin or
agent into the database pods. Wait for the Instance to report the latest
generation as `Ready`.

## Take a storage-backed backup in the UI

1. Open the instance and go to the **Backups** tab.
2. Click **Create backup**.
3. Enter a **Backup name**, and select the **Backup storage** and the **Backup class**. The backup class is pre-selected when the provider has only one.
4. Click **Create**.

The backup appears in the list with its **Status**, **Storage**, **Started** and **Finished** times and **Size**. It is usable for restores once its status is **Succeeded**.

## Schedule storage-backed backups in the UI

You can add schedules when you create an instance — in the **Backups** step — or later on the instance's **Backups** tab.

![The Backups step of the creation wizard](../../images/v2-create-backups-step.png)

1. Click **Create backup schedule**.
2. Enter a name for the schedule and select the **Backup storage**.
3. Set when the backup runs, for example every day at 02:00.
4. Set the **Retention**: **Keep last N backups** keeps a number of backups of this schedule, **Keep for a period** keeps backups for a number of days, weeks or months, and **Keep all** never deletes backups automatically.
5. Click **Create**.

An instance can have several schedules, for example hourly backups kept for a day and daily backups kept for a month, each writing to a different storage.

### Time-based retention

Instead of keeping a number of backups, you can keep backups for a period, such as 30 days. Time-based retention is supported only by providers whose engine supports it — for example PostgreSQL. Providers that don't support it report this in the instance's `BackupConfigured` condition. With `kubectl`:

```yaml
retention:
  type: time
  duration: 30d   # days (d), weeks (w) or months (m)
```

## Configure storage-backed backups with kubectl

Backups are configured in the `spec.backup` section of the instance. Each storage entry can have its own schedules and point-in-time recovery settings:

```yaml
apiVersion: core.openeverest.io/v1alpha1
kind: Instance
metadata:
  name: orders-db
  namespace: demo
spec:
  providerRef:
    name: provider-cloudnative-pg
  backup:
    enabled: true
    classRef:
      name: cnpg-barman-plugin # kubectl get backupclasses
    storages:
      - storageRef:
          name: s3-backups
        schedules:
          - name: daily
            enabled: true
            cron: "0 2 * * *"
            retention:
              type: count
              count: 7
        pitr:
          enabled: true
```

To take a backup on demand, create a `Backup`:

```yaml
apiVersion: backup.openeverest.io/v1alpha1
kind: Backup
metadata:
  name: orders-db-before-migration
  namespace: demo
spec:
  origin:
    type: Instance
    instanceRef:
      name: orders-db
  classRef:
    name: cnpg-barman-plugin
  storageRef:
    name: s3-backups
```

```sh
kubectl get backups -n demo
```

Some backup classes accept extra parameters in `spec.parameters`, for example the backup type (`full`, `diff` or `incr` for PostgreSQL). Check them with `kubectl get backupclass pg -o yaml`.

## Configure volume snapshot backups

First check that the BackupClass has `spec.volumeSnapshot`:

```sh
kubectl get backupclass <class-name> -o jsonpath='{.spec.volumeSnapshot}' | jq
```

An empty object enables snapshot support. `className: Supported` means the Instance may select a VolumeSnapshotClass. `className: None` means the provider uses the CSI driver's default class; do not set `spec.backup.volumeSnapshot.className` in that case.

Add snapshot configuration to the Instance:

```yaml
apiVersion: core.openeverest.io/v1alpha1
kind: Instance
metadata:
  name: orders-db
  namespace: demo
spec:
  # ...
  backup:
    enabled: true
    classRef:
      name: snapshot-capable-class
    volumeSnapshot:
      className: csi-snapshots
      schedules:
        - name: hourly-snapshots
          enabled: true
          cron: "0 * * * *"
          retention:
            type: count
            count: 24
```

Omit `className` to use the default VolumeSnapshotClass, where the provider supports that mode. Schedule names must be unique across all `storages[].schedules[]` and `volumeSnapshot.schedules[]`.

Take one snapshot on demand:

```yaml
apiVersion: backup.openeverest.io/v1alpha1
kind: Backup
metadata:
  name: orders-db-snapshot
  namespace: demo
spec:
  origin:
    type: Instance
    instanceRef:
      name: orders-db
  classRef:
    name: snapshot-capable-class
  volumeSnapshot: {}
```

Set exactly one target: `volumeSnapshot` or `storageRef`. Do not set `parameters` on a snapshot Backup.

The snapshot path depends on the provider's released implementation and the cluster's CSI snapshot controller. Confirm that the class is `Accepted`, that `spec.volumeSnapshot` is present, and that the selected VolumeSnapshotClass exists before creating the Backup.

## Check snapshot configuration

The Instance reports snapshot configuration separately from BackupStorages:

```sh
kubectl get instance orders-db -n demo \
  -o jsonpath='{.status.backup.volumeSnapshot}' | jq
kubectl describe instance orders-db -n demo
```

Common reasons are:

| Reason | Meaning |
| --- | --- |
| `VolumeSnapshotUnsupported` | The selected BackupClass does not support volume snapshots. |
| `VolumeSnapshotOptionUnsupported` | The class does not support the selected snapshot option, such as `className`. |
| `VolumeSnapshotRejected` | The provider cannot apply the configuration, for example because the VolumeSnapshotClass is missing. |

When the provider rejects a changed snapshot configuration, it keeps the last configuration that worked.

## Delete a storage-backed backup

On the **Backups** tab, open the menu of a backup and select **Delete**. Select **Delete backups storage data** to also remove the backup's files from the bucket; otherwise, they stay in the bucket.

With `kubectl`, the same choice is the backup's `spec.deletionPolicy`: `Delete` (default) removes the data, `Retain` keeps it.

Snapshot deletion and retention are implemented by the provider and the CSI snapshot stack. Confirm their behavior for the provider release before relying on `deletionPolicy` for snapshot data.
