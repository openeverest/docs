# Recover MariaDB to a point in time

Set up continuous archiving for a MariaDB instance, delete a table's rows "by
accident", and recover them into a new instance as they were just before the
mistake. The original instance keeps running throughout.

Recovery combines two things in your backup storage: a scheduled physical
backup, and the binary logs written since. See
[Point-in-time recovery](../../backups_and_restore/pitr.md) for how this works
across providers.

## Prerequisites

You need:

- OpenEverest with the MariaDB provider installed (see [Install the provider](create-galera-cluster.md#1-install-the-provider));
- a namespace, `mariadb-demo` in this guide;
- a BackupStorage in that namespace, `s3-backups` in this guide (see [Backup storage](../../backups_and_restore/backup_storage.md));
- `kubectl` and `jq`.

Check that the storage is accepted:

```sh
kubectl get backupstorage s3-backups -n mariadb-demo
```

## 1. Create an instance with point-in-time recovery

Save this as `billing-db.yaml`:

```yaml title="billing-db.yaml"
apiVersion: core.openeverest.io/v1
kind: Instance
metadata:
  name: billing-db
  namespace: mariadb-demo
spec:
  providerRef:
    name: mariadb
  topology:
    type: replication
  deletionPolicy: Cascade
  components:
    engine:
      type: mariadb
      replicas: 2
      resources:
        requests:
          cpu: 500m
          memory: 1Gi
        limits:
          cpu: "1"
          memory: 2Gi
      storage:
        size: 10Gi
  backup:
    enabled: true
    classRef:
      name: mariadb
    storages:
      - storageRef:
          name: s3-backups
        pitr:
          enabled: true
        schedules:
          - name: base
            enabled: true
            cron: "0 * * * *"
            retention:
              type: Time
              duration: 7d
            parameters:
              type: physical
              compression: gzip
```

Three settings are required for point-in-time recovery:

- the `replication` topology;
- `pitr.enabled` on exactly one storage;
- a schedule with `type: physical` on that same storage.

Apply it and wait until the instance is `Ready`:

```sh
kubectl apply -f billing-db.yaml
kubectl wait --for=condition=Ready instance/billing-db \
  -n mariadb-demo --timeout=10m
```

## 2. Add data, then lose it

Save this client as `billing-db-client.yaml`. It reads the connection details
from the Secret that OpenEverest creates:

```yaml title="billing-db-client.yaml"
apiVersion: v1
kind: Pod
metadata:
  name: billing-db-client
  namespace: mariadb-demo
spec:
  containers:
    - name: client
      image: mariadb:lts
      command: ["sleep", "infinity"]
      env:
        - name: DB_HOST
          valueFrom:
            secretKeyRef:
              name: billing-db-conn
              key: host
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: billing-db-conn
              key: username
        - name: MYSQL_PWD
          valueFrom:
            secretKeyRef:
              name: billing-db-conn
              key: password
      volumeMounts:
        - name: ca
          mountPath: /etc/mariadb-ca
          readOnly: true
  volumes:
    - name: ca
      secret:
        secretName: billing-db-conn
        items:
          - key: ca.crt
            path: ca.crt
```

```sh
kubectl apply -f billing-db-client.yaml
kubectl wait --for=condition=Ready pod/billing-db-client \
  -n mariadb-demo --timeout=2m
```

Add three invoices:

```sh
kubectl exec -i -n mariadb-demo billing-db-client -- sh -c \
  'mariadb --host="$DB_HOST" --user="$DB_USER" --ssl-ca=/etc/mariadb-ca/ca.crt --table everest' <<'SQL'
CREATE TABLE invoices (id INT PRIMARY KEY, customer VARCHAR(50));
INSERT INTO invoices VALUES (1, 'Acme'), (2, 'Globex'), (3, 'Initech');
SQL
```

Note the time, in UTC. This is the moment to go back to:

```sh
sleep 5
TARGET=$(date -u +%Y-%m-%dT%H:%M:%SZ)
echo "$TARGET"
sleep 5
```

Now make the mistake:

```sh
kubectl exec -i -n mariadb-demo billing-db-client -- sh -c \
  'mariadb --host="$DB_HOST" --user="$DB_USER" --ssl-ca=/etc/mariadb-ca/ca.crt --table everest' <<'SQL'
DELETE FROM invoices;
SELECT COUNT(*) FROM invoices;
SQL
```

In a real incident, take the time from your application logs, and pick a moment
shortly before the bad change.

## 3. Wait until the archive covers that time

The instance reports the latest time it can be recovered to:

```sh
kubectl get instance billing-db -n mariadb-demo -o json \
  | jq '.status.backup.storages[].pitr'
```

Until the first logs are archived, `state` is `Unavailable`. Then it looks like
this:

```json
{
  "latestRestorableTime": "2030-01-31T12:10:00Z",
  "reason": "WindowAvailable",
  "state": "Available"
}
```

Continue once `state` is `Available` and `latestRestorableTime` is later than
`TARGET`. Binary logs are archived every few minutes, so this can take up to
20 minutes. The same delay is what you can lose if the whole cluster
disappears.

`latestRestorableTime` is the time of the last archived write. It doesn't move
while nothing is written, which is not an error.

## 4. Recover into a new instance

Save this as `billing-db-restored.yaml`, and replace the `date` with your
`TARGET`:

```yaml title="billing-db-restored.yaml"
apiVersion: core.openeverest.io/v1
kind: Instance
metadata:
  name: billing-db-restored
  namespace: mariadb-demo
spec:
  providerRef:
    name: mariadb
  topology:
    type: replication
  deletionPolicy: Cascade
  dataSource:
    type: PointInTime
    pointInTime:
      source:
        instanceRef:
          name: billing-db
        storageRef:
          name: s3-backups
      recoveryTarget: Date
      date: "<your TARGET, for example 2030-01-31T12:00:00Z>"
  components:
    engine:
      type: mariadb
      replicas: 2
      resources:
        requests:
          cpu: 500m
          memory: 1Gi
        limits:
          cpu: "1"
          memory: 2Gi
      storage:
        size: 10Gi
  backup:
    enabled: true
    classRef:
      name: mariadb
    storages:
      - storageRef:
          name: s3-backups
        pitr:
          enabled: true
        schedules:
          - name: base
            enabled: true
            cron: "0 * * * *"
            retention:
              type: Time
              duration: 7d
            parameters:
              type: physical
              compression: gzip
```

The new instance must also use `replication`, and must list the storage that
holds the backups. It has its own schedule and `pitr` here, so that it is
protected as soon as you switch to it. To recover as far as possible instead of
to a date, set `recoveryTarget: Latest` and leave out `date`.

Apply it and wait:

```sh
kubectl apply -f billing-db-restored.yaml
kubectl wait --for=condition=Ready instance/billing-db-restored \
  -n mariadb-demo --timeout=30m
```

The instance reports `Restoring` while it loads the backup and replays the
binary logs. How long that takes depends on the size of both.

If it fails, read the reason:

```sh
kubectl get instance billing-db-restored -n mariadb-demo -o json \
  | jq '.status.conditions[] | select(.type == "DataSourceReady")'
```

The usual cause is a date outside the recovery window. The data source can't be
changed, so delete the new instance and create it again with another date.

## 5. Check the recovered data

`Ready` means that MariaDB runs, not that the data is what you expect. Query it.
The recovered instance has its own endpoint and CA, so give it its own client:

```sh
sed 's/billing-db/billing-db-restored/g' billing-db-client.yaml \
  | kubectl apply -f -
kubectl wait --for=condition=Ready pod/billing-db-restored-client \
  -n mariadb-demo --timeout=2m
```

```sh
kubectl exec -i -n mariadb-demo billing-db-restored-client -- sh -c \
  'mariadb --host="$DB_HOST" --user="$DB_USER" --ssl-ca=/etc/mariadb-ca/ca.crt --table everest' <<'SQL'
SELECT * FROM invoices;
SQL
```

```text
+----+----------+
| id | customer |
+----+----------+
|  1 | Acme     |
|  2 | Globex   |
|  3 | Initech  |
+----+----------+
```

The rows are back. In the original instance the table is still empty.

You can now either copy the missing rows back into the original instance, or
point the application at the `billing-db-restored-conn` Secret. The host,
passwords and CA are all different from the original's. Keep the original until
you are sure that you don't need it.

## Before you rely on this

- **Back up often enough.** After a failover, archiving resumes only with the
  next physical backup, and the time in between can't be recovered. A frequent
  schedule keeps that gap short.
- **Match the retention to your needs.** You can't go back further than the
  oldest physical backup you keep.
- **Practise.** Repeat this recovery regularly with a copy of your real data and
  measure how long it takes.

## Clean up

```sh
kubectl delete pod billing-db-client billing-db-restored-client -n mariadb-demo
kubectl delete instance billing-db-restored billing-db -n mariadb-demo
```

## Next steps

- [Restore from a backup](../general/restore-from-backup.md)
- [Create backups](../../backups_and_restore/create_backups.md)
- [Monitoring](../../use/monitoring.md)
