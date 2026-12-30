# How OpenEverest works

This page describes what gets installed and which component does what. Knowing this makes it easier to find the right logs when something goes wrong.

## What gets installed

OpenEverest is technology-agnostic: the core installs no database operator, no monitoring stack and no backup tooling. Everything technology-specific comes from extensions that you install separately.

| Release | Installed with | Namespace | Components |
| --- | --- | --- | --- |
| Core (`openeverest`) | `oci://ghcr.io/openeverest/charts/openeverest` chart | `openeverest-system` | `openeverest-server`, `openeverest-controller`, the Plugin Hub, the OpenEverest CRDs |
| CRDs (`openeverest-crds`), from the first upgrade on | `oci://ghcr.io/openeverest/charts/openeverest-crds` chart | `openeverest-system` | The OpenEverest CRDs, which the core chart installs only on its first install |
| Each provider | The provider's chart | `openeverest-system` | The provider controller, usually the Kubernetes Operator it drives, its `Provider` resource, backup classes and presets |
| Each monitoring extension | The extension's chart | `openeverest-system` | A controller and the `MonitoringClass` it serves |
| Each generic plugin | The plugin's chart | `openeverest-system` | The plugin's `Plugin` resource and, optionally, a backend |

The release and namespace names are those of a fresh installation that follows [Install OpenEverest](../install/install_everest_helm_charts.md). An installation upgraded from OpenEverest v1 with `openeverest-v1-to-v2` runs in `everest-system` and keeps the name of its v1 Helm release; `helm list -n everest-system` shows them.

- **`openeverest-server`** serves the UI and the REST API. It authenticates users, checks RBAC, and reads and writes OpenEverest custom resources.
- **`openeverest-controller`** runs the technology-agnostic controllers: backup storages, backups, restores, backup imports, monitoring bindings and plugin registration.
- **`<release>-plugin-hub`** (for example `openeverest-plugin-hub`) is the [Plugin Hub](../extend/hub.md) plugin.

## What happens when you create an instance

1. You log in and get an access token.
2. You create an instance in the UI or through the API. `openeverest-server` checks your permissions and creates an `Instance` resource.
3. The provider named in `spec.providerRef` sees the new `Instance` and creates the resources of its Kubernetes Operator — for example a `PerconaPGCluster` for the PostgreSQL provider.
4. The Operator creates the pods, volumes and services.
5. The provider reports the progress in the `Instance` status: conditions, ready pods per component and connection details. If no provider picks the instance up, `openeverest-controller` says so with the `Unattended` condition.

Backups and restores follow the same pattern: you create a `Backup` or `Restore`, `openeverest-controller` validates and tracks it, and the provider has its Operator carry it out.

Monitoring works through bindings: when an instance lists a monitoring destination, `openeverest-controller` creates a `MonitoringBinding`, and either the provider or a monitoring extension configures the collection. See [Monitoring](../use/monitoring.md).

## Where versions and forms come from

Each provider ships its supported versions, topologies and UI schema in its `Provider` resource. OpenEverest reads them from there; it does not query an external version service. To get new versions, upgrade the provider.

## Logs to check

Start with `openeverest-server` for UI, API and permission errors, then the provider for problems with instances, then the Operator. See [Diagnostics](troubleshoot.md) for the commands.
