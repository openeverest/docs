# Change and delete instances

## Change an instance

1. Open the instance from the **Instances** page.
2. On the **Overview** tab, find the card with the setting you want to change — for example *Resources*, *Proxy* or *Advanced configuration* — and click **Edit**.
3. Change the values and click **Save**.

The instance shows **Applying changes** while the provider rolls out the change, then returns to **Ready**. A highly available instance usually stays available meanwhile, shown as **Applying changes · available**.

Which settings you can change after creation is decided by the provider. Cards without an **Edit** button are read-only, and some fields can only be set at creation. The topology is one of them for now: a change is refused unless the provider supports it, and no provider does yet.

Some changes are refused whichever way you make them, in the UI, with `kubectl` or from Git:

- removing `replicas`, `storage` or a component's `type` once set: set a new value instead;
- removing `topology.type` once set, or changing it;
- changing the StorageClass of a component's volumes;
- a storage size of 0, or, for most providers, leaving out the engine's storage size;
- setting `resources` without a memory limit on a component that holds data, or a request above its limit.

Removing `resources` is allowed: the component then runs without requests or limits. See [Why was my change rejected?](instance_defaults.md#why-was-my-change-rejected).

### Scale an instance

- **Vertical scaling** — change the CPU and memory limits and requests of a component.
- **Horizontal scaling** — change the number of nodes or replicas of a component, or the number of shards for sharded topologies.
- **Storage** — increase the disk size. This works only if the StorageClass allows volume expansion (`allowVolumeExpansion: true`). Most storage cannot be shrunk.

Scaling a component may restart its pods one at a time.

### Change the version

If the provider allows version changes, the version card has an **Edit** button. A version change usually restarts the instance's pods. Check the provider's documentation for the supported upgrade paths.

### Maintenance and disruptive changes

Some changes can only be applied by restarting the instance or taking it offline — for example a new image delivered by a provider upgrade. The `spec.maintenance` section of the `Instance` controls which of these the provider applies automatically:

```yaml
spec:
  maintenance:
    autoApproveUpTo: NonDisruptive   # NonDisruptive | RollingRestart | Downtime
```

Actions above this level wait in `status.pendingMaintenance`. To approve one, copy its `approvalToken` into `spec.maintenance.approved`. See [Instance](../crd/instance.md#maintenance).

## Delete an instance

1. On the **Instances** page, open the **Actions** menu of the instance, or open the instance and click **Actions**.
2. Select **Delete**.
3. Type the name of the instance to confirm.
4. Choose whether to keep the backups:
    - With **Keep backups storage data** selected, the instance's `Backup` and `Restore` resources are kept, and you can later [create a new instance](../how-tos/general/restore-from-backup.md#restore-into-a-new-instance) from them.
    - Otherwise, the backups are deleted together with the instance.
5. Click **Delete**.

:::danger

Deleting an instance permanently deletes its data volumes. You can't undo it. Back up the data first if you may need it.

:::

The same choice is available with `kubectl` through the instance's `spec.deletionPolicy`: `Cascade` (default) deletes the instance's backups and restores, `Orphan` keeps them.

```sh
kubectl delete instance orders-db -n demo
```

## Suspend, resume and restart

Suspending, resuming and restarting instances from the UI is not available in OpenEverest 2 yet.
