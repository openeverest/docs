# Backups after the upgrade

The upgrade keeps every backup v1 took, but v2 writes its own backups and logs to a new path. This page says what you can restore after the upgrade, and how.

## What happens to backups

- **v1's backups stay where v1 wrote them**, at the prefix `<database name>/<v1 database UID>/` of each backup storage. The tool never deletes or prunes them. Keep them until v1's retention would have expired them, then delete them yourself.
- **`adopt` converts each backup v1 lists as succeeded** to a Backup of the same name in the Instance's namespace, which v2 can restore as a snapshot. Their origin is `External`. Failed backups, and backups or databases deleted in v1 while keeping their data, aren't brought over: their data stays in the storage, where a [backup import](../../crd/backups.md#backupimport) can find it.
- **v2 backs each adopted database up to a path of its own.** The backup schedules and point-in-time recovery settings of v1 become those of the Instance. Right after the handover, `adopt` takes a first full backup of each MongoDB and PXC database under v2. For PostgreSQL, the operator takes it, and `adopt` waits until the Instance's point-in-time recovery window has started.

v2 can't restore backups kept in Azure Blob Storage, nor MongoDB or PostgreSQL backups kept in Google Cloud Storage. See [Azure Blob Storage](assess.md#azure-blob-storage) and [Google Cloud Storage](assess.md#google-cloud-storage).

## The point-in-time recovery gap

v2 streams the database's log to its new path from its first full backup on. So, under v2, point-in-time recovery of an adopted database reaches:

- **no point before the handover**, the moment `adopt` handed the database over to its Instance;
- **no point between the handover and the end of v2's first full backup**. That backup runs once adoption has rolled the database's pods, which takes a few minutes, up to about 20 for PXC, and then takes about as long as v1's last backup did.

`plan` warns about it for each database with point-in-time recovery, with an estimate of the window, and `adopt` again before you confirm. `status` shows a database caught between the two, and the `adopt` report records, for each database, when it was handed over and when v2's first full backup completed.

To check where an Instance's recovery window starts, see [Check the recovery window](../../backups_and_restore/pitr.md#check-the-recovery-window).

| | PXC | MongoDB | PostgreSQL |
| --- | --- | --- | --- |
| Point-in-time recovery to before the handover | Not in v2. The [runbook](#runbook-recover-to-a-point-in-time-before-the-handover) reaches the end of v1's binary logs, up to about 60 seconds before the handover. | Not in v2. The [runbook](#runbook-recover-to-a-point-in-time-before-the-handover) reaches the end of v1's oplog, up to 10 minutes before the handover. | Not in v2. The [runbook](#runbook-recover-to-a-point-in-time-before-the-handover) reaches the end of v1's WAL archive: the segment in flight at the handover is lost. |
| First full backup under v2 | Taken by `adopt` right after the Instance is ready. | Taken by `adopt` right after the Instance is ready. | Taken by the operator; `adopt` waits for the recovery window to start. |
| Restore to a point in the gap | **Don't.** v2 accepts the restore, which then never ends ([provider-percona-xtradb-cluster#99](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/99)). | **Don't.** v2 accepts the restore, which then never ends ([provider-percona-server-mongodb#206](https://github.com/openeverest/provider-percona-server-mongodb/issues/206)). | v2 refuses it. |
| v1's backups | Converted, and kept at their prefix. | Converted, and kept at their prefix. | Converted, and kept at their prefix. |
| Restore a converted v1 backup | Into a **new** Instance with a memory limit of **2G or more** ([provider-percona-xtradb-cluster#97](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/97)). | Into a **new** Instance, with a **user Secret** holding the database's credentials. | Into a **new** Instance. A restore into the same one hangs ([provider-percona-postgresql#153](https://github.com/openeverest/provider-percona-postgresql/issues/153)). |

Recovering to a point in time before the handover from v2 is tracked in [openeverest/openeverest#3904](https://github.com/openeverest/openeverest/issues/3904).

## Restore a converted v1 backup

Restore v1's backups **into a new Instance**, never into the adopted one: restore is a snapshot restore of the backup, without the logs after it.

1. Find the converted backups of the database. They have the names of v1's backups, and their path in the storage starts with the database's name:

    ```sh
    kubectl get backups -n sales -o json | jq -r '.items[]
      | select(.spec.origin.type == "External")
      | [.metadata.name, .spec.origin.external.path, .status.state] | @tsv'
    ```

2. Write the new Instance from the adopted one, with the backup as its data source:

    ```sh
    kubectl get instance orders -n sales -o json | jq --arg backup <converted-backup> '{
        apiVersion, kind,
        metadata: {name: "orders-restored", namespace: .metadata.namespace},
        spec: (.spec | .dataSource = {type: "Backup", backup: {backupRef: {name: $backup}}})
      }' > orders-restored.json
    ```

    Review it before you apply it, and drop its backup schedules if the restored Instance doesn't need them. Then make the changes the engine needs:

    - **PXC**: set the engine's memory limit to 2G or more, enough for the buffer pool v1 configured. Below that, the restore runs out of memory and leaves the cluster paused ([provider-percona-xtradb-cluster#97](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/97)).
    - **MongoDB**: the backup holds the database's system users, so the new Instance must use the same credentials. Create a Secret labelled `openeverest.io/definition=user` with the keys of the source database's users Secret — `MONGODB_BACKUP_USER`, `MONGODB_BACKUP_PASSWORD`, `MONGODB_CLUSTER_ADMIN_USER`, `MONGODB_CLUSTER_ADMIN_PASSWORD`, `MONGODB_CLUSTER_MONITOR_USER`, `MONGODB_CLUSTER_MONITOR_PASSWORD`, `MONGODB_DATABASE_ADMIN_USER`, `MONGODB_DATABASE_ADMIN_PASSWORD`, `MONGODB_USER_ADMIN_USER` and `MONGODB_USER_ADMIN_PASSWORD` — and set `spec.userSecretRef.name` to it. The source's users Secret is the one its Percona cluster names:

        ```sh
        kubectl get psmdb orders -n sales -o jsonpath='{.spec.secrets.users}'
        ```

    - **PostgreSQL**: nothing more.

3. Apply it, and follow the restore as for any [restore into a new Instance](../../how-tos/general/restore-from-backup.md#restore-into-a-new-instance):

    ```sh
    kubectl apply -f orders-restored.json
    ```

Once the data is checked, move your applications to the new Instance, or copy back what you need.

## Runbook: recover to a point in time before the handover

v2 can't recover an adopted database to a point in time before its handover. v1's backups and logs hold most of that history, and the Percona operators can restore from them directly. This runbook restores a v1 database to a point in time before the handover into a **scratch cluster**, a separate Kubernetes cluster, from where you can export the data you need.

v1's logs don't reach the handover itself. They end with the last log v1 uploaded, and nothing flushes the log in flight before the handover:

- **MongoDB**: Percona Backup for MongoDB uploads the oplog in 10-minute slices, so v1's path can end up to 10 minutes before the handover.
- **PostgreSQL**: the WAL segment in flight at the handover isn't archived to v1's path, and v1 archives a segment at least every 60 seconds.
- **PXC**: the binary log collector uploads every 60 seconds, so up to about the last minute before the handover may be only in v2's path.

Changes made after the end of v1's logs can't be recovered with this runbook. Flushing each engine's log to v1's path before the handover is planned in [openeverest/openeverest#4021](https://github.com/openeverest/openeverest/issues/4021).

:::danger[Verify in a scratch cluster first]

This is a manual procedure with the Percona operators' own custom resources, outside OpenEverest. Rehearse it on a copy before you rely on it, and check the field names against the documentation of the operator version you install.

**Never write to v1's prefix.** Use it only as a restore source: don't enable backups, schedules or point-in-time recovery against it in the scratch cluster. Writing there would damage the only copy of that history. Delete the scratch cluster once you have exported the data.

:::

### 1. Gather what you need

- **The target time**, in UTC. It must lie after a v1 full backup and before the end of the last log v1 uploaded, which can be some minutes before the handover. Find that end in v1's prefix:

    ```sh
    # MongoDB: the end of the newest oplog chunk, the second timestamp in its name (YYYYMMDDhhmmss)
    aws s3 ls --recursive s3://<bucket>/<database name>/<v1 UID>/pbmPitr/ --endpoint-url <endpoint> | sort | tail -1
    # PXC: the upload time of the newest binary log
    aws s3 ls s3://<bucket>/<database name>/<v1 UID>/pitr/ --endpoint-url <endpoint> | grep -v gtid-set | grep binlog_ | sort | tail -1
    # PostgreSQL: the upload time of the newest WAL segment
    aws s3 ls --recursive s3://<bucket>/<database name>/<v1 UID>/archive/ --endpoint-url <endpoint> | sort | tail -1
    ```

    Changes made after that are not in v1's path, and the runbook can't recover them.

    :::warning

    A PXC restore to a time after its last binary log reports `Succeeded`, but stops at the end of that log. Check the target against the newest binary log before you restore, and check the data afterwards.

    :::

- **The database's v1 prefix**, `<database name>/<v1 database UID>`. The paths of the converted backups start with it (see [Restore a converted v1 backup](#restore-a-converted-v1-backup)). Before `finalize`, the UID is also that of the DatabaseCluster:

    ```sh
    kubectl get databasecluster orders -n sales -o jsonpath='{.metadata.uid}'
    ```

- **The base backup**: the newest v1 full backup that completed before the target time. List them in the storage, under the prefix:

    ```sh
    aws s3 ls s3://<bucket>/<database name>/<v1 UID>/ --endpoint-url <endpoint>
    ```

- **The storage**: bucket, endpoint URL, region, and an access key that can read it. Those of v1's backup storage are in its v2 BackupStorage and credentials Secret.
- **The operator version** the database ran on, which the v2 provider runs too. The `assess` report has it:

    ```sh
    jq '.payload.engines[] | {engine, operatorVersions}' openeverest-v1-to-v2-<context>/assess.json
    ```

### 2. Prepare the scratch cluster

Install the Percona operator of the engine at that version, from the [Percona Helm charts](https://github.com/percona/percona-helm-charts), with one release per engine:

```sh
helm repo add percona https://percona.github.io/percona-helm-charts/
helm install pxc-operator percona/pxc-operator --version <operator version> \
  --namespace scratch --create-namespace
helm install psmdb-operator percona/psmdb-operator --version <chart version> \
  --set image.tag=<operator version> --namespace scratch --create-namespace
helm install pg-operator percona/pg-operator --version <operator version> \
  --namespace scratch --create-namespace
```

The pxc-operator and pg-operator charts deploy the operator of their own version. A psmdb-operator chart can deploy another patch release, such as chart 1.23.1 with operator 1.23.0: set `image.tag` to the operator version for an exact match.

Create the storage credentials Secret in the namespace `scratch`:

```sh
kubectl create secret generic v1-s3 -n scratch \
  --from-literal=AWS_ACCESS_KEY_ID=<access key> \
  --from-literal=AWS_SECRET_ACCESS_KEY=<secret key>
```

### 3. Restore

Create a small cluster of the engine in `scratch`, as below, then restore it. The operators' example clusters run three nodes and three proxies with anti-affinity, which the scratch cluster doesn't need. Use the images of the source, which `kubectl get pxc|psmdb|pg <name> -n <namespace> -o yaml` shows; the ones below are examples. Use v1's storage settings: when its storage doesn't verify TLS or is S3-compatible storage that needs path-style URLs, set the matching options.

#### PXC

The PXC cluster must use the system users of the source database: copy its users Secret, which the source's Percona cluster names in `spec.secretsName`, into `scratch`, and name it in the scratch cluster's `spec.secretsName`. The scratch cluster needs `spec.backup.image`, and no backup storage or point-in-time recovery of v1. Don't copy v1's `spec.pxc.configuration`: v1 sized `innodb_buffer_pool_size` from the source's memory, above what a small cluster's limit allows. The operator's default configuration is enough:

```yaml
apiVersion: pxc.percona.com/v1
kind: PerconaXtraDBCluster
metadata:
  name: scratch-pxc
  namespace: scratch
spec:
  crVersion: 1.20.0                 # the operator version
  secretsName: <copy of the source's users Secret>
  unsafeFlags:
    pxcSize: true
    proxySize: true
  pxc:
    size: 1
    image: percona/percona-xtradb-cluster:8.4.8-8.1
    resources:
      requests: {cpu: 600m, memory: 1G}
      limits: {memory: 1G}
    volumeSpec:
      persistentVolumeClaim:
        resources:
          requests:
            storage: 2Gi            # at least the source's data size
  haproxy:
    enabled: true
    size: 1
    image: percona/haproxy:2.8.18-1
  backup:
    image: percona/percona-xtrabackup:8.4.0-5.1
```

Then restore the base backup and replay the binary logs up to the target time, with `backupSource` and `pitr.backupSource`:

```yaml
apiVersion: pxc.percona.com/v1
kind: PerconaXtraDBClusterRestore
metadata:
  name: before-handover
  namespace: scratch
spec:
  pxcCluster: scratch-pxc
  backupSource:
    destination: s3://<bucket>/<database name>/<v1 UID>/<base backup>
    s3:
      bucket: <bucket>/<database name>/<v1 UID>
      credentialsSecret: v1-s3
      region: <region>
      endpointUrl: <endpoint>
  pitr:
    type: date
    date: "2026-12-20 13:59:00"
    backupSource:
      s3:
        bucket: <bucket>/<database name>/<v1 UID>/pitr
        credentialsSecret: v1-s3
        region: <region>
        endpointUrl: <endpoint>
```

v1 kept the binary logs under `pitr/` of the database's prefix. A target past the newest of them reports `Succeeded` all the same: check the data.

#### MongoDB

The MongoDB cluster must use the system users of the source database: copy its users Secret, which the source's Percona cluster names in `spec.secrets.users`, into `scratch`, and name it in the scratch cluster's `spec.secrets.users`. The scratch cluster needs `spec.backup.enabled: true`, for Percona Backup for MongoDB, with point-in-time recovery off and no storage of v1:

```yaml
apiVersion: psmdb.percona.com/v1
kind: PerconaServerMongoDB
metadata:
  name: scratch-psmdb
  namespace: scratch
spec:
  crVersion: 1.23.1                 # the operator version
  image: percona/percona-server-mongodb:7.0.43-23
  secrets:
    users: <copy of the source's users Secret>
  unsafeFlags:
    replsetSize: true
  replsets:
    - name: rs0
      size: 1
      resources:
        limits: {cpu: 600m, memory: 1G}
      volumeSpec:
        persistentVolumeClaim:
          resources:
            requests:
              storage: 2Gi          # at least the source's data size
  sharding:
    enabled: false
  backup:
    enabled: true
    image: percona/percona-backup-mongodb:2.15.0
```

Then restore the base backup, a logical one, and replay the oplog up to the target time:

```yaml
apiVersion: psmdb.percona.com/v1
kind: PerconaServerMongoDBRestore
metadata:
  name: before-handover
  namespace: scratch
spec:
  clusterName: scratch-psmdb
  pitr:
    type: date
    date: "2026-12-20 13:59:00"
  backupSource:
    type: logical
    destination: s3://<bucket>/<database name>/<v1 UID>/<base backup>
    s3:
      bucket: <bucket>
      prefix: <database name>/<v1 UID>
      credentialsSecret: v1-s3
      region: <region>
      endpointUrl: <endpoint>
```

The base backup's name is the time Percona Backup for MongoDB gave it, such as `2026-12-20T10:00:21Z`. Percona Backup for MongoDB refuses a target that no oplog chunk covers.

:::warning

For the restore, the operator sets v1's prefix as the scratch cluster's backup storage, and leaves it there: Percona Backup for MongoDB writes its `.pbm.init` marker there. Don't take a backup or enable point-in-time recovery on the scratch cluster: either would write to v1's prefix. Delete the cluster once you have exported the data. You can run further restores on the same cluster: the operator resyncs the backup metadata from the backup source itself.

:::

#### PostgreSQL

PostgreSQL restores while it creates the cluster, with `spec.dataSource.pgbackrest` naming v1's pgBackRest repository. v1 used the stanza `db` and the repository path `/<database name>/<v1 UID>`. pgBackRest reads the S3 keys from a configuration Secret:

```sh
cat > s3.conf <<'EOF'
[global]
repo1-s3-key=<access key>
repo1-s3-key-secret=<secret key>
EOF
kubectl create secret generic v1-pgbackrest -n scratch --from-file=s3.conf
```

Then create the cluster with this data source, and with its own backup repository on a volume, never on v1's path:

```yaml
apiVersion: pgv2.percona.com/v2
kind: PerconaPGCluster
metadata:
  name: before-handover
  namespace: scratch
spec:
  crVersion: 3.1.1                  # the operator version
  image: percona/percona-distribution-postgresql:17.12.1-2
  postgresVersion: 17               # the source's major version
  instances:
    - name: instance1
      replicas: 1
      dataVolumeClaimSpec:
        accessModes: [ReadWriteOnce]
        resources:
          requests:
            storage: 2Gi            # at least the source's data size
  proxy:
    pgBouncer:
      replicas: 1
      image: percona/percona-pgbouncer:1.26.1-2
  dataSource:
    pgbackrest:
      stanza: db
      configuration:
        - secret:
            name: v1-pgbackrest
      global:
        repo1-path: /<database name>/<v1 UID>
        repo1-s3-uri-style: path        # for S3-compatible storage, such as MinIO
        repo1-storage-verify-tls: "n"   # when v1's storage doesn't verify TLS
      repo:
        name: repo1
        s3:
          bucket: <bucket>
          endpoint: <endpoint>        # v1's endpoint URL as it is, scheme included
          region: <region>
      options:
        - --type=time
        - --target="2026-12-20 13:59:00+00"
  backups:
    pgbackrest:
      image: percona/percona-pgbackrest:2.60.1-2
      repos:
        - name: repo1
          volume:
            volumeClaimSpec:
              accessModes: [ReadWriteOnce]
              resources:
                requests:
                  storage: 1Gi
```

pgBackRest picks the newest backup before the target time. When the target lies past v1's newest WAL, the restore fails with `recovery ended before configured recovery target was reached`: the cluster stays initializing while its restore Job retries. Delete the cluster and choose an earlier target.

### 4. Check, export and clean up

Once the restore is done, check the data at the target time, export what you need with the engine's own tools (`mysqldump`, `mongodump`, `pg_dump`), and load it where it belongs. Then delete the scratch cluster, and its copies of the credentials.
