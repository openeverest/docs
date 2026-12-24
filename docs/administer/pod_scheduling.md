# Pod scheduling

Pod scheduling rules decide on which Kubernetes nodes the pods of an instance run. Use them to keep replicas apart for high availability, to place instances on dedicated or faster nodes, or to keep them away from nodes reserved for other workloads.

Scheduling is configured per **component** — the engine, a proxy, config servers and so on — so each part of an instance can have its own rules.

## Defaults

If a component has no `schedulingPolicy`, the provider applies its documented placement. The Percona providers and Valkey prefer to put each pod of a component on a different node, with a *preferred* pod anti-affinity on `kubernetes.io/hostname`: replicas spread over the nodes there are, and a single-node cluster still runs them all. See [Defaults and required fields](../use/instance_defaults.md#per-provider) for each provider.

A `schedulingPolicy` that you set replaces the provider's placement as a whole:

- `schedulingPolicy: {}` means no placement rules at all.
- A policy that sets only a `nodeSelector` or `tolerations` drops the default anti-affinity. To keep it, write the anti-affinity into the policy too.
- Removing `schedulingPolicy` brings the provider's placement back.

A rule that requires more nodes than the cluster has shows a **cannot be scheduled** warning on the instance instead of quietly running two members on the same node.

## Set rules in the UI

1. When you create an instance, open **Configure more options** and go to the **Advanced Configuration** step. For an existing instance, click **Edit** on the card that holds the pod scheduling policy on the **Overview** tab.
2. Under **Pod scheduling policy**, select the component tab, for example **engine** or **proxy**.
3. Click **Add rule group** and define the affinity rules: node affinity, pod affinity or pod anti-affinity, whether each is required or preferred, and the labels to match.
4. Save.

![Pod scheduling policy in the Advanced Configuration step](../images/v2-create-advanced-step.png)

The pod scheduling editor is available for providers that enable it in their UI schema.

## Set rules with kubectl

Each component has a `schedulingPolicy` with the standard Kubernetes fields:

| Field | Purpose |
| --- | --- |
| `nodeSelector` | Run pods only on nodes with these labels. |
| `affinity` | Node affinity, pod affinity and pod anti-affinity rules. |
| `tolerations` | Allow pods onto nodes with matching taints. |
| `topologySpreadConstraints` | Spread pods evenly across zones or nodes. |
| `schedulerName` | Use a scheduler other than the default one. |

Which fields a component accepts is defined by the provider — check the topology's `supportedFields` in the `Provider` resource.

For example, to run the PostgreSQL engine only on nodes labeled `workload=databases`, tolerate the taint on those nodes, and keep at most one engine pod per zone:

```yaml
spec:
  components:
    engine:
      schedulingPolicy:
        nodeSelector:
          workload: databases
        tolerations:
          - key: workload
            operator: Equal
            value: databases
            effect: NoSchedule
        topologySpreadConstraints:
          - maxSkew: 1
            topologyKey: topology.kubernetes.io/zone
            whenUnsatisfiable: DoNotSchedule
```

Providers built on the OpenEverest provider runtime add the labels of the component's pods to constraints that have no `labelSelector`, so you usually don't need to write one.

## Run a small test cluster

The defaults of the Percona providers and Valkey run on a single-node local cluster. If a provider's placement requires more nodes than the cluster has, turn it off:

```yaml
spec:
  components:
    engine:
      replicas: 3
      schedulingPolicy: {}
```
