# MariaDB how-tos

These guides cover MariaDB-specific topologies, connections, and recovery in
OpenEverest. They use the MariaDB provider, which runs MariaDB with the
community `mariadb-operator`.

## Choose a topology

The topology is set when the instance is created and can't be changed later.

| Topology | What you get | Use it for |
| --- | --- | --- |
| `standalone` | One server. | Development, and workloads that can wait for a pod to restart. |
| `galera` | A cluster of three or more nodes (an odd number) that commit synchronously. | Failover without losing committed transactions. |
| `replication` | One primary and one or more replicas, copied asynchronously. | Read scaling and point-in-time recovery. |

Point-in-time recovery works only with `replication`. Both cluster topologies
can run MaxScale, a proxy that splits reads and writes.

With `replication`, name a [backup storage](../../backups_and_restore/backup_storage.md)
in `spec.backup` even if you don't schedule backups. It is needed to add replicas
later, and to rebuild the old primary after a failover.

## Users and databases

Every instance starts with a database named `everest` and a user, also named
`everest`, that has all privileges on that database only. Its credentials are
in the `<instance>-conn` Secret.

The operator limits this user to 20 concurrent connections, and resets the
limit if you change it. If your application needs a larger connection pool,
another database, or its own privileges, create a user for it. The same Secret
holds the `root` credentials for that, under `admin-host`, `admin-username` and
`admin-password`. Anyone who can read the Secret can therefore connect as
`root`.

## Start here

- [Create a MariaDB Galera cluster](create-galera-cluster.md)
- [Split reads and writes with MaxScale](split-reads-and-writes-with-maxscale.md)
- [Recover MariaDB to a point in time](recover-to-a-point-in-time.md)
