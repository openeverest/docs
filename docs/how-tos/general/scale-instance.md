# Scale an instance

Change an instance's replica count, CPU, memory, or storage without recreating
the data workload. The available fields and their meaning come from the
installed provider, so inspect the provider before changing a component.

## Prerequisites

You need:

- an Instance in **Ready** state;
- capacity for any pods or volumes you are adding;
- a copy of the current Instance if you manage recovery or configuration
  records outside the cluster;
- permission to update the Instance and read its status.

List the provider's supported components and topologies:

```sh
kubectl get provider <provider-name> -o yaml
```

Do not assume that `replicas` has the same meaning for every technology. It can
mean total database members, replicas per shard, proxy pods, or another
component-specific count.

## 1. Scale horizontally

Horizontal scaling changes the number of pods for a component. For example,
increase the PostgreSQL engine from three to four replicas:

```yaml title="scale-replicas.yaml"
spec:
  components:
    engine:
      replicas: 4
```

Apply only that field:

```sh
kubectl patch instance orders-db -n demo --type=merge \
  -p '{"spec":{"components":{"engine":{"replicas":4}}}}'
```

Alternatively, edit the **Resources** card in the UI and save the new replica
count.

Before scaling up, check cluster capacity and topology constraints such as
anti-affinity, quorum requirements, and the minimum replica count. Adding a
pod that the scheduler or provider cannot place can leave the instance
`ApplyingChanges`.

## 2. Watch the component

Watch the coarse status:

```sh
kubectl get instances -n demo -w
```

Inspect the component's current, ready, and desired replica counts:

```sh
kubectl get instance orders-db -n demo -o json \
  | jq '.status.components[]'
```

Typical fields are:

```json
{
  "name": "engine",
  "replicas": 4,
  "readyReplicas": 4,
  "desiredReplicas": 4
}
```

During scale-out, `desiredReplicas` changes first. For example, a component can
temporarily report `replicas: 4`, `readyReplicas: 3`, and
`desiredReplicas: 4` while the new pod starts.

Use conditions to distinguish availability from completion:

```sh
kubectl get instance orders-db -n demo -o json \
  | jq '.status.conditions[] | select(.type == "Available" or .type == "Ready")'
```

- `Available=True` means clients can use the instance.
- `Ready=True` means the latest spec has been applied completely.
- `ApplyingChanges` in the Ready condition means the provider is still
  converging the requested spec.

Do not consider a scale complete only because a new pod exists. Wait for every
component to report its desired ready-replica count and for `Ready=True`.

## 3. Scale CPU or memory

Vertical scaling changes a component's resource requests, limits, or both.
For example:

```sh
kubectl patch instance orders-db -n demo --type=merge \
  -p '{"spec":{"components":{"engine":{"resources":{"limits":{"memory":"2Gi"}}}}}}'
```

Choose requests and limits together. A request reserves scheduling capacity;
a limit controls the maximum resource use. The provider can reject an invalid
combination or a resource shape that its operator cannot apply.

Resource changes often require a rolling restart. Providers classify the
expected disruption and follow the Instance's maintenance policy.

## 4. Approve a maintenance action

By default, disruptive changes are held after the provider accepts the spec.
The Instance can remain available while it waits:

```sh
kubectl get instance orders-db -n demo -o json \
  | jq '.status.pendingMaintenance'
```

A pending action includes a description, severity, and one-time token:

```json
[
  {
    "approvalToken": "<approval-token>",
    "description": "Apply a pod rollout for changed resources",
    "severity": "RollingRestart"
  }
]
```

Review the severity and description before approving:

```sh
token=$(kubectl get instance orders-db -n demo \
  -o jsonpath='{.status.pendingMaintenance[0].approvalToken}')

kubectl patch instance orders-db -n demo --type=merge \
  -p "{\"spec\":{\"maintenance\":{\"approved\":\"$token\"}}}"
```

Then watch `Ready`, `Available`, and the component's ready-replica count.
The token approves only that listed action; it does not authorize future
maintenance.

If a recurring maintenance policy is appropriate, set the maximum disruption
the team accepts:

```yaml
spec:
  maintenance:
    autoApproveUpTo: RollingRestart
```

Use this only when the application and operations team accept the named
disruption level. `Downtime` is broader than `RollingRestart`.

## 5. Increase storage

Storage expansion requires:

- a StorageClass with `allowVolumeExpansion: true`;
- a provider that supports volume expansion;
- a larger requested size. Most providers cannot shrink a volume.

Check the StorageClass:

```sh
kubectl get storageclass
```

Find the class used by the Instance's PVCs and confirm that its
`ALLOWVOLUMEEXPANSION` column is `true`.

Increase the volume request:

```sh
kubectl patch instance orders-db -n demo --type=merge \
  -p '{"spec":{"components":{"engine":{"storage":{"size":"10Gi"}}}}}'
```

The provider can keep the Instance `ApplyingChanges` while the CSI driver and
filesystem resize progress. When complete, verify every component volume:

```sh
kubectl get pvc -n demo
```

Compare both the PVC request and capacity with the Instance spec. A
`Bound` PVC with the old capacity is not proof that filesystem expansion is
complete.

## Roll back or recover

- **Replica count:** patch the count back only if the provider supports
  scale-in and the remaining members can preserve quorum and data.
- **CPU or memory:** restore the previous resource values. The provider can
  require another maintenance approval.
- **Storage:** Kubernetes volume sizes normally cannot be decreased. Restore
  from backup into a correctly sized Instance instead.

If a change is not converging, inspect the conditions before changing the
spec again:

```sh
kubectl describe instance orders-db -n demo
kubectl get events -n demo --sort-by=.lastTimestamp
```

Avoid stacking another resource, topology, or storage edit while a resize or
rollout is still running. First confirm `Ready=True`, no relevant operation is
active, and the component counts match the desired spec.

## Next steps

- [Change and delete instances](../../use/manage_instances.md)
- [Connect an application securely](connect-to-instance.md)
- [Create backups](../../backups_and_restore/create_backups.md)
- [Pod scheduling](../../administer/pod_scheduling.md)
