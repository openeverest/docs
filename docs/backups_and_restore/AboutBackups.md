# About backups

OpenEverest gives providers a common backup workflow — targets, on-demand backups, schedules and restores — while the provider decides how the data is actually backed up, for example with pgBackRest for PostgreSQL or Percona Backup for MongoDB. Point-in-time recovery, import and volume snapshots are available only when the provider and its BackupClass support them.

:::note

Backup support depends on the provider. Most database providers support backups, and many support point-in-time recovery. Check the provider's capabilities in the Plugin Hub or in its README.

:::

## Building blocks

```mermaid
graph LR
  BS[(Backup storage<br/>S3 bucket)]
  VS[(CSI volume<br/>snapshots)]
  BC[Backup class<br/>installed by the provider]
  I[Instance]
  B[Backup]
  R[Restore]
  I -- registers storages,<br/>schedules, PITR --> BS
  I -- configures snapshot<br/>schedules --> VS
  I -- uses --> BC
  B -- of --> I
  B -- written to --> BS
  B -- targets --> VS
  R -- applies a backup<br/>or point in time --> I
```

- **Backup storage** — a bucket or other place to write backups to, defined once per namespace and shared by the instances in it. Its type is a backup storage class; OpenEverest ships `s3` for S3-compatible object storage. See [Backup storage](backup_storage.md).
- **Volume snapshots** — CSI snapshots of an Instance's volumes. They stay with the cluster's snapshot implementation and are not copied to a BackupStorage.
- **Backup class** — describes how backups are taken and which targets a provider supports. A class can support backup storage, volume snapshots, or both. Providers install their backup classes, so you normally just pick one. List them with `kubectl get backupclasses`.
- **Backup** — one backup of an instance, taken on demand or by a schedule.
- **Schedule** — a cron schedule on an instance that creates backups for a storage or volume snapshot target, with optional retention.
- **Point-in-time recovery (PITR)** — continuous upload of the instance's transaction log to a storage, so you can restore to any moment within the recovery window.
- **Restore** — applies a backup or a point in time to an instance.

## What you can do

| Task | Where |
| --- | --- |
| Add a bucket for backups | **Settings** > **Backups storages** — [Backup storage](backup_storage.md) |
| Take a backup now, or schedule backups | The instance's **Backups** tab — [Create backups](create_backups.md) |
| Enable point-in-time recovery | The instance's **Backups** tab — [Point-in-time recovery](pitr.md) |
| Restore an instance from a backup or a point in time | **Actions** > **Restore from a backup** — [Restore from a backup](../how-tos/general/restore-from-backup.md) |
| Create a new instance from a backup | **Actions** > **Create DB from a backup** — [Restore into a new Instance](../how-tos/general/restore-from-backup.md#restore-into-a-new-instance) |
| Create an instance from a backup that is already in a bucket | **Import database** — [Import a backup from storage](../how-tos/general/restore-from-backup.md#import-a-backup-from-storage) |

## Recommendations

- Store backups outside the Kubernetes cluster that runs the instances, ideally in another region or account.
- Treat a CSI volume snapshot as a snapshot of the current cluster's storage, not automatically as an off-cluster recovery copy.
- Use a schedule rather than relying on on-demand backups, and set retention so the bucket does not grow forever.
- Enable point-in-time recovery for instances where losing even a few hours of data is not acceptable.
- Test your restores regularly by [creating a new instance from a backup](../how-tos/general/restore-from-backup.md#restore-into-a-new-instance).
