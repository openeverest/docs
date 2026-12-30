# Create an instance

You can create an instance from the provider's default preset in a few clicks, or go through every option the provider offers. You need at least one [provider](../../install/install_providers.md) installed and a namespace to create the instance in — see [Namespaces](../../administer/manage_namespaces.md).

## Create an instance in the UI

1. On the **Instances** page, click **Create** and select a provider. When no instances exist yet, click the provider's tile instead.

    ![Select a provider](../../images/v2-create-select-provider.png)

2. Fill in the basic information:

    - **Namespace** — where the instance and its resources are created.
    - **Display name** — the name of the instance. It must be unique in the namespace.
    - **Topology** — shown when the provider offers more than one, for example *replica set* or *sharded* for MongoDB. The provider's default topology is pre-selected, or, when the provider declares none, the first topology the form supports.
    - **Preset** — shown when [instance presets](../../administer/instance_presets.md) exist. A preset pre-fills the rest of the form. The form starts from the provider's [default preset](../../administer/instance_presets.md#default-presets) for the topology, and every field stays editable.

    The **Summary** on the right shows the configuration the instance will get.

    ![Create an instance with the defaults](../../images/v2-create-quick.png)

3. Click **Create** to use these values, or **Configure more options** to change them.

The instance appears on the **Instances** page with the status **Creating** and becomes **Ready** when it is up. See [Instance status](../../use/instances.md#instance-status).

## Configure more options

**Configure more options** walks you through the settings step by step. The steps and fields come from the provider, so they are different for each technology. You can jump to any step with the edit icons in the summary.

For example, a PostgreSQL provider can have these steps:

| Step | What you configure |
| --- | --- |
| **Backups** | Backup schedules and point-in-time recovery. You need a [backup storage](../../backups_and_restore/backup_storage.md) first. |
| **Database Version** | The engine version. |
| **Resources** | Number of nodes, disk size, CPU and memory limits and requests. |
| **Proxy** | The connection pooler: type, number of nodes, resources and how clients reach it (**Exposure**). |
| **Advanced Configuration** | Custom engine configuration parameters and the [pod scheduling policy](../../administer/pod_scheduling.md) for each component. |

![The Resources step for a PostgreSQL instance](../../images/v2-create-resources-step.png)

A Valkey instance, by contrast, asks for the number of shards and replicas per shard, TLS settings and whether to expose metrics.

![The summary for a Valkey instance](../../images/v2-create-quick-valkey.png)

Some sections are optional and have an **Enable** switch. While a section is off, its fields are not sent. See [Defaults and required fields](../../use/instance_defaults.md) for what the provider does with each field left out.

Click **Create** on the last step to create the instance.

## Create an instance with the openeverest CLI

`openeverest instance create` builds the instance from the provider's default preset for the topology, and prints which preset it used and its sizes:

```sh
openeverest auth login --server http://localhost:8080 --username admin
openeverest instance create --name orders-db --namespace demo --provider percona-xtradb-cluster
```

`instance create` goes through the OpenEverest API, so log in first with `openeverest auth login`, which stores the session; the server address is the one you [expose OpenEverest](../../install/install_everest_helm_charts.md#expose-openeverest) on. The API commands of the CLI are a preview: their flags and output may still change in a minor release.

- `--topology` chooses the topology. Without it, the CLI uses the provider's default topology.
- `--storage-size`, `--cpu` and `--memory` size the `engine` component instead of the default preset. `--cpu` and `--memory` set the requests and the limits alike.
- `--preset` or `--clusterpreset` start from another preset, and `--set` or `-f` change single fields.
- `--dry-run=server -o yaml` prints the instance the server would store, without creating it. See [Get a complete manifest](../../use/instance_defaults.md#get-a-complete-manifest).

When the provider names no default preset for the topology, or names one that doesn't exist, `openeverest instance create` fails, names `spec.components.engine.storage.size` and the missing preset, and lists the provider's presets: pass `--clusterpreset` or `--storage-size`. To get the `openeverest` CLI, see [Users](../../administer/manage_users.md#manage-built-in-users-with-the-openeverest-cli).

## Create an instance with kubectl

An instance is an `Instance` custom resource, so you can also create it with `kubectl` or a GitOps tool. OpenEverest never defaults capacity: most providers require the engine's `storage.size`, and an instance without `resources` runs without requests or limits. Shape, such as the number of replicas, has provider defaults. See [Defaults and required fields](../../use/instance_defaults.md) for each provider's defaults and a minimal manifest. The following example uses the CloudNativePG provider for PostgreSQL:

```yaml title="orders-db.yaml"
apiVersion: core.openeverest.io/v1
kind: Instance
metadata:
  name: orders-db
  namespace: demo
spec:
  providerRef:
    name: cloudnative-pg
  topology:
    type: replicaSet
  components:
    engine:
      type: postgresql
      replicas: 3
      resources:
        requests:
          cpu: "500m"
          memory: 1Gi
        limits:
          cpu: "1"
          memory: 1Gi
      storage:
        size: 5Gi
```

```sh
kubectl apply -f orders-db.yaml
```

If the instance is rejected, the error names the field. See [Why was my change rejected?](../../use/instance_defaults.md#why-was-my-change-rejected). If the provider reports a problem later, the reason is in the instance's status and in the provider's logs. To find the topologies, components and versions a provider supports, look at its `Provider` resource. `openeverest instance create --dry-run=server -o yaml` is a quick way to get a valid starting point.

```sh
kubectl get provider cloudnative-pg -o yaml
```

See [Instance](../../crd/instance.md) for the full reference. For a complete, tested PostgreSQL workflow, see [Create a PostgreSQL instance with CloudNativePG](../postgresql/create-cloudnative-pg-instance.md).

## Next steps

- [Connect to the instance](connect-to-instance.md).
- [Set up backups](../../backups_and_restore/create_backups.md).
