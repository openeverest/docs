# Known issues of the upgrade from v1

These are open at the time of writing. They are tracked under [openeverest/openeverest#3905](https://github.com/openeverest/openeverest/issues/3905) and in the providers' repositories. Each entry says what you see, what to do, and where it is tracked.

## Before the upgrade

- **v1's `everestctl namespaces add` hangs** when OLM installs the operators but no Subscription records their ClusterServiceVersion. To recover, delete the namespace, then add it again → [openeverest/openeverest#4039](https://github.com/openeverest/openeverest/issues/4039).
- **Monitored databases block with `NoMonitoringRelease`**: no release of monitoring-pmm can take PMM monitoring over yet. Turn monitoring off for them in v1, or pass `--ignore-blocker=NoMonitoringRelease` to upgrade them without monitoring; see [Monitoring](assess.md#monitoring) → [monitoring-pmm#27](https://github.com/openeverest/monitoring-pmm/issues/27).
- **PostgreSQL databases block with `NoProviderRelease`**: adoption with provider-percona-postgresql 0.8.0 creates a schema named `postgres` that comes before `public` in the `postgres` user's search path, so the tool doesn't choose 0.8.0 by itself. Pin it and fix the search path afterwards; see [PostgreSQL provider release](assess.md#postgresql-provider-release) → [provider-percona-postgresql#152](https://github.com/openeverest/provider-percona-postgresql/issues/152).

## During adoption

- **PostgreSQL: every pod rolls**, as adoption sets resource requests from the limits and replaces the pgBackRest image. Expected; `plan` lists it → [provider-percona-postgresql#150](https://github.com/openeverest/provider-percona-postgresql/issues/150), [#151](https://github.com/openeverest/provider-percona-postgresql/issues/151).
- **MongoDB: PMM stays enabled with no image** on a cluster whose Instance has no monitoring. The tool turns PMM off in the handover; nothing to do → [provider-percona-server-mongodb#205](https://github.com/openeverest/provider-percona-server-mongodb/issues/205).
- **PXC: the Instance reads `EngineError` for about two minutes** after the handover, while the binlog collector rolls. `adopt` waits it out → [provider-percona-xtradb-cluster#98](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/98).
- **PXC: the binlog collector crash-loops after a restart**, with `open /tmp/pitr-timeline: no such file or directory`, and the Instance stays not ready. No workaround yet → [provider-percona-xtradb-cluster#100](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/100).
- **PXC with ProxySQL: one extra outage of about 12 seconds**, when ProxySQL's `pxc-monit` sidecar restarts after the PXC pod is replaced. Nothing to do: it recovers by itself → [provider-percona-xtradb-cluster#103](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/103).
- **Single-node PXC: rarely, a pod restarted by adoption hangs for about 10 minutes** before it serves, then crashes on port 33062 already in use and starts again. Wait; adopt single-node PXC databases in a maintenance window → [provider-percona-xtradb-cluster#109](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/109).

## After adoption

- **Single-node PXC: a backup can crash garbd, then the node**: one or two outages of about 50 seconds while writes are blocked. v1's backups do it too. Schedule backups of single-node PXC databases outside busy hours → [provider-percona-xtradb-cluster#101](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/101).
- **MongoDB: raising the CR version to 1.24 takes down a cluster with backups and user-provided certificates only.** Don't approve that maintenance on such a cluster until it is fixed → [provider-percona-server-mongodb#204](https://github.com/openeverest/provider-percona-server-mongodb/issues/204).
- **PXC and MongoDB: raising the CR version must drop the init image `switch` pinned.** `adopt` checks that the pin is gone; nothing to do → [provider-percona-xtradb-cluster#95](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/95), [provider-percona-server-mongodb#203](https://github.com/openeverest/provider-percona-server-mongodb/issues/203).
- **PXC: uninstalling the provider leaves the operator's validating webhook**, which blocks every PXC write. After an uninstall, delete the leftover PXC `ValidatingWebhookConfiguration` → [provider-percona-xtradb-cluster#96](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/96).
- **PostgreSQL: a failed WAL archive is reported as a success**: the operator's `archive_command` exits with 0 when pgBackRest fails, so the segment is lost to point-in-time recovery without an error. It affects v1 too. Watch pgBackRest's errors in the database's logs → [provider-percona-postgresql#156](https://github.com/openeverest/provider-percona-postgresql/issues/156).
- **PostgreSQL: "cannot change immutable backup spec" is logged on every Backup reconcile.** Harmless → [provider-percona-postgresql#154](https://github.com/openeverest/provider-percona-postgresql/issues/154).

## Backups and restores

See [Backups after the upgrade](backups.md) for what to do.

- **No point-in-time recovery to before the handover**, and v1's own logs end up to some minutes before it, as nothing flushes them first. Use the [runbook](backups.md#runbook-recover-to-a-point-in-time-before-the-handover) → [openeverest/openeverest#3904](https://github.com/openeverest/openeverest/issues/3904), [#4021](https://github.com/openeverest/openeverest/issues/4021).
- **MongoDB and PXC: a restore to a point in time between the handover and v2's first backup never ends.** Don't restore to a point in that gap → [provider-percona-server-mongodb#206](https://github.com/openeverest/provider-percona-server-mongodb/issues/206), [provider-percona-xtradb-cluster#99](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/99).
- **PostgreSQL: restoring an imported v1 backup into the same Instance hangs.** Restore it into a new Instance → [provider-percona-postgresql#153](https://github.com/openeverest/provider-percona-postgresql/issues/153).
- **PXC: a restore runs out of memory and leaves the cluster paused** when the buffer pool exceeds the memory limit. Give the target Instance 2G of memory or more → [provider-percona-xtradb-cluster#97](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/97).
- **PXC: after restoring a v1 backup into a new Instance, ProxySQL denies `root`** until it syncs the users. Connect through the PXC Service, or wait → [provider-percona-xtradb-cluster#102](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/102).
- **MongoDB: after a point-in-time restore, a restore from an imported v1 backup fails** with `get backup meta: not found` → [provider-percona-server-mongodb#207](https://github.com/openeverest/provider-percona-server-mongodb/issues/207).
- **Sharded MongoDB: restoring an imported v1 backup into a new Instance can fail** with `get backup meta: not found`. Delete the Restore `<instance>-datasource`: the runtime creates it again, and the new restore finds the backup → [provider-percona-server-mongodb#214](https://github.com/openeverest/provider-percona-server-mongodb/issues/214).
- **A backup import can list an Instance's own backups a second time.** The tool deletes the duplicates its own imports make → [openeverest/openeverest#4005](https://github.com/openeverest/openeverest/issues/4005).
