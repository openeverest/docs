# Known issues of the upgrade from v1

These issues are known in OpenEverest 2.0.0. Each entry says what you see, what to do, and where it is tracked.

## Before the upgrade

- **v1's `everestctl namespaces add` hangs** when OLM installs the operators but no Subscription records their ClusterServiceVersion. To recover, delete the namespace, then add it again → [openeverest/openeverest#4039](https://github.com/openeverest/openeverest/issues/4039).

For databases that can't be upgraded as they are, see [Blockers and their workarounds](assess.md#blockers-and-their-workarounds).

## After adoption

- **PXC: the binlog collector can crash-loop after a restart**, which stops point-in-time recovery uploads. The Instance then reports its recovery window as unavailable, with the reason `CollectorCrashLooping`. Check the window after adoption → [provider-percona-xtradb-cluster#100](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/100).
- **Single-node PXC: a backup can briefly block writes** when it finishes. v1's backups do it too. Schedule backups of single-node PXC databases outside busy hours → [provider-percona-xtradb-cluster#101](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/101).
- **MongoDB: the CR version stays below 1.24 on a cluster with backups and user-provided certificates only**, until the Secret `<cluster>-pbm` with the backup agent's certificate exists. Create it to go on → [provider-percona-server-mongodb#204](https://github.com/openeverest/provider-percona-server-mongodb/issues/204).
- **PXC and MongoDB: raising the CR version must drop the init image `switch` pinned.** `adopt` checks that the pin is gone; nothing to do → [provider-percona-xtradb-cluster#95](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/95), [provider-percona-server-mongodb#203](https://github.com/openeverest/provider-percona-server-mongodb/issues/203).

## Backups and restores

See [Backups after the upgrade](backups.md) for what to do.

- **No point-in-time recovery to before the handover**, and v1's own logs end up to some minutes before it, as nothing flushes them first. Use the [runbook](backups.md#runbook-recover-to-a-point-in-time-before-the-handover) → [openeverest/openeverest#3904](https://github.com/openeverest/openeverest/issues/3904), [#4021](https://github.com/openeverest/openeverest/issues/4021).
- **PostgreSQL: the recovery window can read as unavailable** after adoption. Reporting it needs Percona Operator for PostgreSQL 3.1.2 or later and, on an existing database, a maintenance action that you approve: see `status.pendingMaintenance` and [Maintenance](../../use/manage_instances.md#maintenance-and-disruptive-changes) → [provider-percona-postgresql#171](https://github.com/openeverest/provider-percona-postgresql/issues/171).
