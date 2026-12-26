# Defaults and required fields

You don't have to write every field of an `Instance`. For each field you leave out, OpenEverest and the provider either refuse the instance, apply one documented default, or give the absence one documented meaning. This page explains the rule, lists what each provider does, and explains why the server refuses some changes.

:::info[Availability]

This page describes OpenEverest 2.0.0 GA and the provider releases built for it. Earlier 2.0.0 previews filled in storage sizes and resources that the instance didn't set.

:::

## The rule

OpenEverest fills in a value only if one value works well for most users. This is the test the [Kubernetes API conventions](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#defaulting) set for a default.

- **Capacity is never defaulted.** Storage size, CPU and memory depend on your data and your load, so no value suits most users. The engine's `storage.size` is required, unless you choose `storage.type: Ephemeral` where the provider supports it. Leaving out `resources`, or setting `resources: {}`, means no requests or limits, as for any Kubernetes container.
- **Shape has defaults.** The number of replicas, the topology, the number of shards and the proxy type have one default per provider and topology, listed [below](#per-provider).
- **Some absences have a documented meaning.** For example, sidecars get a documented constant size. Leaving out `storage` never means "in memory": you choose that with `storage.type: Ephemeral`.
- **Clients suggest capacity.** The UI and `everestctl` start from the provider's [default preset](#default-presets) and write its values into the instance, so everything that sizes the instance is in its `spec`.

Shape defaults and documented constants are **frozen** from each provider's first release built for OpenEverest 2.0.0 until its first release built for 2.1. A provider upgrade therefore never reshapes or resizes a running instance through a default. Presets can change between releases: they only affect instances created afterwards, which carry the values explicitly.

### Every field at a glance

| Field | When you leave it out |
| --- | --- |
| Engine `storage` | **Required.** |
| `storage.type` | `Persistent`: the data is kept on a volume of `storage.size` that outlives the pods. `Ephemeral` keeps it only as long as each pod, for example in memory, and is accepted only by providers that support it (Valkey). It can't be changed once the instance exists. |
| `storage.size` | **Required** when `storage.type` is `Persistent`. It must be greater than 0. Not allowed with `Ephemeral`. |
| `storage.storageClass` | The cluster's default StorageClass. It can't be changed once set, and isn't allowed with `Ephemeral`. |
| Engine and proxy `resources` | No requests or limits. `resources: {}` means the same. |
| Sidecar `resources`, such as an exporter or a backup agent | A documented constant of the provider, as limits only. |
| `replicas`, the number of shards, the proxy type | The provider's default for the topology. |
| Components that the operator needs, such as a MySQL proxy | Deployed with their defaults, as if you had written `{}`. |
| `topology.type` | The provider's default topology, which the instance then keeps. See [The topology](#the-topology). |
| `version` | The provider's default version. |
| `service.serviceType` | `ClusterIP`: the component isn't reachable from outside the cluster. |
| `schedulingPolicy` | The provider's documented placement. `schedulingPolicy: {}` means no placement rules. |

### Rules for `resources`

- When you set `resources` on a component that holds data, it must include `limits.memory`, because MongoDB, MySQL, PostgreSQL and Valkey size their caches from the memory they get. A CPU limit is never required, and proxies are exempt.
- No request may exceed its limit, on any component.
- `resources` is replaced as a whole: what you set is all the component gets. If you set only limits, Kubernetes sets each missing request to its limit.

### The topology

- A change of `topology.type` is refused unless the provider supports it, and no provider does yet.
- An instance without `topology.type` keeps the topology it was created with. The provider records it in `status.topology.type` before it creates anything, and uses it for as long as `topology.type` is unset, even if the provider's default changes later. Removing `topology.type` from a running instance therefore changes nothing, and you can still set it to that topology.
- Commit `topology.type` with the rest of the manifest. `status` isn't kept in Git, nor in most backups of the object, so an instance created again without `topology.type` gets the provider's default topology at that time.

## Per provider

The tables list what each provider does when a field is left out. Fields that aren't listed have no default: they are optional settings of the provider.

### Percona Server for MongoDB

Provider `percona-server-mongodb`, topologies `replicaSet` (the default) and `sharded`.

| Field | When you leave it out |
| --- | --- |
| `topology.type` | `replicaSet` |
| `topology.parameters.numShards` (`sharded`) | 2 |
| `engine.replicas` | 3 |
| `engine.storage.size` | Required |
| `configServer.replicas` (`sharded`) | 3 |
| `configServer.storage.size` (`sharded`) | Required |
| `proxy.replicas` (mongos, `sharded`) | 3 |
| `resources` of the engine, the config servers and mongos | No requests or limits |
| `hidden` (`replicaSet`) | No hidden members. When you add them, their `resources` and `storage` follow the engine's, so leave them out to match the engine. |
| `backupAgent.resources` | Limits of 300m CPU and 1G memory. `resources: {}` means no limits. |
| `schedulingPolicy`, every component | Prefer one pod per node: a preferred pod anti-affinity on `kubernetes.io/hostname`. A single-node cluster still runs every pod. |

The memory-limit rule applies to the engine and the config servers, not to mongos. The provider also checks its own minimums, such as an odd number of engine members, and the error names the field.

**Default presets:** `psmdb-replicaset` (`replicaSet`) and `psmdb-sharded` (`sharded`, 2 shards). Both run 3 engine members with limits of 1 CPU and 4Gi memory and 25Gi of storage. `psmdb-sharded` adds 3 mongos with 1 CPU and 2Gi, and 3 config servers with 1 CPU, 2Gi and 25Gi.

A minimal replica set:

```yaml
apiVersion: core.openeverest.io/v1alpha1
kind: Instance
metadata:
  name: catalog-db
  namespace: demo
spec:
  providerRef:
    name: percona-server-mongodb
  topology:
    type: replicaSet
  components:
    engine:
      type: mongod
      storage:
        size: 25Gi
```

A minimal sharded cluster names the config servers and mongos too:

```yaml
apiVersion: core.openeverest.io/v1alpha1
kind: Instance
metadata:
  name: catalog-db
  namespace: demo
spec:
  providerRef:
    name: percona-server-mongodb
  topology:
    type: sharded
  components:
    engine:
      type: mongod
      storage:
        size: 25Gi
    configServer:
      type: mongod
      storage:
        size: 25Gi
    proxy:
      type: mongod
```

### Percona XtraDB Cluster

Provider `percona-xtradb-cluster`, topology `cluster`.

| Field | When you leave it out |
| --- | --- |
| `engine.replicas` | 3 |
| `engine.storage.size` | Required |
| `engine.resources` | No requests or limits. Without a memory limit, the PXC nodes get a minimal MySQL configuration with a 128M buffer pool; with one, it is sized from the limit. |
| `proxy` | Required: write at least `proxy: {}`. |
| `proxy.type` | `haproxy`. The other type is `proxysql`. |
| `proxy.replicas` | 3 |
| `proxy.resources` | No requests or limits |
| `proxy.storage.size` | 2Gi for the ProxySQL volume. HAProxy has no volume. |
| `schedulingPolicy`, engine and proxy | Prefer one pod per node: a preferred pod anti-affinity on `kubernetes.io/hostname`. |

A `proxysql` proxy whose memory is bounded needs at least 1G: its memory limit, or its memory request when it sets no limit. HAProxy's sizing, such as the default preset's 200Mi, is too small for it. Without `resources`, ProxySQL uses what it needs. The engine's `storage.size` can't be set below the size of its volumes.

**Default preset:** `pxc-cluster`, with 3 PXC nodes with limits of 1 CPU and 3Gi memory and 25Gi of storage, behind 3 HAProxy pods with limits of 200m CPU and 200Mi memory.

A minimal instance:

```yaml
apiVersion: core.openeverest.io/v1alpha1
kind: Instance
metadata:
  name: orders-db
  namespace: demo
spec:
  providerRef:
    name: percona-xtradb-cluster
  components:
    engine:
      storage:
        size: 25Gi
    proxy: {}
```

### Percona Distribution for PostgreSQL

Provider `provider-percona-postgresql`, topology `cluster`.

| Field | When you leave it out |
| --- | --- |
| `engine.replicas` | 2 |
| `engine.storage.size` | Required |
| `engine.resources` | No requests or limits |
| `proxy` | Required: write at least `proxy: {}`. Set `replicas: 0` to run without PgBouncer. |
| `proxy.type` | `pgbouncer`, the only type |
| `proxy.replicas` | 2 |
| `proxy.resources` | No requests or limits |
| `schedulingPolicy`, engine and proxy | The operator spreads PostgreSQL pods across nodes and zones when it can (`ScheduleAnyway`), so a single node runs them too. `schedulingPolicy: {}` means no policy. |

When `resources` sets a limit but no request, the request is set to the limit on a new cluster.

**Default preset:** `pg-small`, with 2 PostgreSQL instances with limits of 1 CPU and 2Gi memory and 25Gi of storage, and 2 PgBouncer pods with limits of 200m CPU and 128Mi memory.

A minimal instance:

```yaml
apiVersion: core.openeverest.io/v1alpha1
kind: Instance
metadata:
  name: orders-db
  namespace: demo
spec:
  providerRef:
    name: provider-percona-postgresql
  components:
    engine:
      storage:
        size: 25Gi
    proxy: {}
```

### Percona Server for MySQL

Provider `percona-server-mysql`, topologies `groupreplication` (the default) and `async`.

| Field | When you leave it out |
| --- | --- |
| `topology.type` | `groupreplication` |
| `engine.replicas` | 3 |
| `engine.storage.size` | Required |
| `proxy` | Deployed, as if you had written `proxy: {}`, because the operator treats running without a proxy as unsafe. Set `replicas: 0` to run without it; the provider then warns that clients must reach MySQL directly. |
| `proxy.type` | `router` (MySQL Router) for `groupreplication`, `haproxy` for `async`. `groupreplication` also accepts `haproxy`. |
| `proxy.replicas` | 3 |
| `orchestrator` (`async`) | Deployed with 3 replicas, as if you had written `orchestrator: {}`. Set `replicas: 0` to run without it; the provider then warns that async replication has no automatic failover. |
| `resources`, every component | No requests or limits. The provider warns when the engine has no memory limit. |
| `schedulingPolicy`, every component | Prefer one pod per node: a preferred pod anti-affinity on `kubernetes.io/hostname`. `schedulingPolicy: {}` also turns off the operator's own anti-affinity. |

**Default presets:** `ps-groupreplication-small` (`groupreplication`) and `ps-async-small` (`async`). Both run 3 MySQL nodes with limits of 1 CPU and 3Gi memory and 25Gi of storage, behind 3 proxies: MySQL Router with 200m CPU and 256Mi memory, or HAProxy with 200m CPU and 200Mi memory. `ps-async-small` doesn't size Orchestrator.

A minimal instance, a group replication cluster of 3 MySQL nodes behind 3 MySQL Router pods:

```yaml
apiVersion: core.openeverest.io/v1alpha1
kind: Instance
metadata:
  name: orders-db
  namespace: demo
spec:
  providerRef:
    name: percona-server-mysql
  components:
    engine:
      storage:
        size: 25Gi
```

:::note

Until the provider publishes its default topology to OpenEverest, the UI and `everestctl` pick `async` when you don't choose a topology, and the UI shows an instance without `topology.type` but can't edit it. Set `topology.type` to be sure. An instance without `topology.type` runs as `groupreplication`.

:::

### Valkey

Provider `valkey`, topologies `replication` (the default) and `cluster`.

| Field | When you leave it out |
| --- | --- |
| `topology.type` | `replication` |
| `topology.parameters.numShards` (`cluster`) | 3 |
| `engine.replicas` | 1 replica per shard |
| `engine.storage` | **Required.** Set `storage.type: Ephemeral` to keep the data in memory only, or `storage.size` to keep each node's data on a volume. |
| `engine.resources` | No requests or limits |
| `monitoring.resources` | Limits of 100m CPU and 128Mi memory for the exporter. `resources: {}` means no limits. |
| `schedulingPolicy` | The members of each shard prefer separate nodes: a preferred pod anti-affinity on `kubernetes.io/hostname`. |

Persistence is chosen at creation: the operator can neither add it to a cluster nor remove it, so `storage.type` can't change once the instance exists. An instance created by an earlier preview without `storage`, or with a `storage` without a size, keeps running in memory only. When the engine has a memory limit and its configuration sets no `maxmemory`, the provider sets `maxmemory` to 75% of the limit.

**Default presets:** `valkey-dev` (`replication`), a primary and 1 replica, and `valkey-dev-cluster` (`cluster`), 3 shards of a primary and 1 replica. Both set limits of 1 CPU and 2Gi memory and `storage.type: Ephemeral`, so the data lives in memory only.

A minimal instance, a primary and 1 replica in memory only:

```yaml
apiVersion: core.openeverest.io/v1alpha1
kind: Instance
metadata:
  name: session-cache
  namespace: demo
spec:
  providerRef:
    name: valkey
  topology:
    type: replication
  components:
    engine:
      type: valkey
      storage:
        type: Ephemeral
```

:::note

Until the provider publishes its default topology to OpenEverest, the UI and `everestctl` pick `cluster` when you don't choose a topology, and the UI shows an instance without `topology.type` but can't edit it. Set `topology.type` to be sure. An instance without `topology.type` runs as `replication`.

:::

## Default presets

Each provider's chart installs one default `ClusterInstancePreset` per topology, and names it in the topology's `defaultPreset` in the `Provider`. The UI's create form and `everestctl instance create` start from it, and write its values into the instance. See [Default presets](../administer/instance_presets.md#default-presets).

## Get a complete manifest

To get a manifest for Git that names every size, have `everestctl` build the instance from the default preset and the server validate it, without creating it:

```sh
everestctl instance create --name orders-db --namespace demo \
  --provider percona-xtradb-cluster --dry-run=server -o yaml > orders-db.yaml
```

Add `--topology`, `--storage-size`, `--cpu`, `--memory` or `--set` to change what it builds. The output is the instance as the server would store it. Before you commit it, remove the fields the server fills in: `metadata.managedFields`, `metadata.uid`, `metadata.resourceVersion`, `metadata.creationTimestamp`, `metadata.generation` and `status`. A committed `managedFields` breaks the next server-side apply.

## Why was my change rejected?

The `Instance` CRD and the provider refuse writes that would lose data or silently change what runs. The error names the field.

| Change | Error | What to do |
| --- | --- | --- |
| Changing `topology.type` | The provider names the topology the instance runs | Set it back to that topology, or leave it unset. No provider supports changing the topology yet. |
| Changing `storage.type` | The provider names the type the component has | Set it back. No provider supports changing it yet. |
| `storage.type: Ephemeral` on a provider that doesn't support it | The provider names the component and the topology | Set `storage.size` instead. |
| Removing `replicas`, `storage` or a component's `type` once set | `spec.components[engine].replicas: Forbidden: may not be removed once set` | Set the value you want instead. To go back to a default, write the default value. Removing a whole component is allowed. |
| Changing or removing `storage.storageClass` once set | `may not be changed or removed once set` | A volume's StorageClass can't change. To move to another class, [restore a backup into a new instance](../how-tos/general/restore-from-backup.md#restore-into-a-new-instance). |
| `storage` without a `size`, or a size of 0 | `spec.components[engine].storage.size: Required value` or `must be greater than 0` | Set the size, or `storage.type: Ephemeral` where the provider supports it. |
| A `size` or `storageClass` with `storage.type: Ephemeral` | `may not be set when type is Ephemeral` | Remove them, or use `Persistent`. |
| An engine without `storage` | The provider names `storage` | Set `storage.size`, or `storage.type: Ephemeral` where the provider supports it. |
| `resources` without `limits.memory` on a component that holds data | The provider names `limits.memory` | Add a memory limit, or remove `resources` to run without requests or limits. |
| A request above its limit | The provider names the request | Lower the request or raise the limit. |
| A Percona XtraDB Cluster `proxysql` proxy with less than 1G of memory | The provider names the proxy's memory | Raise its memory limit, or its request when it sets no limit, to 1G, or remove `resources`. |

If the provider is down when you change `topology.type`, the change can get through, but it isn't applied: the instance is [stalled](../crd/instance.md#when-an-instance-is-stalled) and keeps running its topology until you set `topology.type` back.

A write that changes a component's `type` may drop or change its `storage` in the same write. For example, a Percona XtraDB Cluster proxy that moves from ProxySQL to HAProxy can drop the ProxySQL volume.

Removing `resources` or `schedulingPolicy` is accepted with a warning: the component then runs without requests or limits, or with the provider's default placement, and its pods may restart.

### Instances created before storage.size was required

An instance stored by an earlier preview may have a `storage` without a `size`. Its volumes keep the size they have and are never resized, and it stays ready. The provider reports a `StorageSizeRequired` warning, on writes and as a `ValidationWarning` event, that says which size to set. You can still edit such an instance, with `kubectl` or through the OpenEverest API, while you leave `storage` unchanged. Set `storage.size` to the size of the volumes.

## Deleting an instance deletes its data

Deleting an instance deletes its volumes, and with them its data, for every provider on this page. The `spec.deletionPolicy` of the instance decides whether its backups are kept. Percona Server for MySQL also deletes the users and internal Secrets that the operator generated. See [Delete an instance](manage_instances.md#delete-an-instance).

## GitOps

A field you leave out means the same on every apply, so re-applying a manifest never changes what runs. Removing a field from Git has these effects:

| You remove from Git | Result |
| --- | --- |
| `replicas`, `storage` or a component's `type` | Rejected. Keep them in Git, and change them by setting a new value. |
| `topology.type` | The instance keeps the topology it runs. |
| `storage.type: Ephemeral` | Rejected: the type falls back to `Persistent`, which would change it. |
| `resources` | No requests or limits. The pods restart. |
| `schedulingPolicy` | The provider's default placement. |
| `service.serviceType` | `ClusterIP`. |

Commit `topology.type` even when it is the provider's default: an instance created again from Git without it gets the default topology at that time. See [The topology](#the-topology).

`schedulingPolicy` is replaced as a whole. Setting `schedulingPolicy: {}` means no placement rules, and a `schedulingPolicy` that sets only a `nodeSelector` drops the provider's default anti-affinity. To keep the anti-affinity, write it into the policy too. See [Pod scheduling](../administer/pod_scheduling.md).

With server-side apply, `resources` and `schedulingPolicy` are atomic: one field manager owns each group as a whole. When the UI or another manager changed a group that your GitOps tool applies, the next server-side apply conflicts on the whole group.
