# Monitoring

OpenEverest installs no monitoring system, agents or metrics stack. Instead, it connects instances to the monitoring system you already run — PMM, Prometheus, VictoriaMetrics or another one — through **monitoring extensions**. What an instance can send, and to which systems, depends on its provider.

For metrics about OpenEverest itself, such as how many instances there are, which ones need attention and when they were last backed up, see [OpenEverest metrics](../reference/metrics.md).

:::note[Maturity]

Monitoring extensions are released separately from OpenEverest. Each one has its own [maturity level](../extend/maturity.md), shown in the Plugin Hub. Check it before you rely on one in production.

:::

## How it works

```mermaid
graph LR
  X[Monitoring extension] -- installs and serves --> C[MonitoringClass<br/>e.g. pmm]
  D[MonitoringDestination<br/>your server, in a namespace] -- classRef --> C
  I[Instance] -- spec.monitoring.destinations --> D
  I -. core creates .-> B[MonitoringBinding]
  B -- configured by --> P[Provider or extension]
  P --> S[(Your monitoring system)]
```

| Resource | Scope | Created by | What it is |
| --- | --- | --- | --- |
| `MonitoringClass` | Cluster | A monitoring extension | A monitoring technology, such as `pmm` or `prometheus`, and the settings and authentication methods its destinations accept. |
| `MonitoringDestination` | Namespace | You | One monitoring server: its address, credentials and TLS settings. Instances in the same namespace can send to it. |
| `Instance.spec.monitoring.destinations` | Instance | You | The destinations an instance sends to — up to 8 — with optional per-instance parameters. |
| `MonitoringBinding` | Namespace | OpenEverest | One per instance and destination. It records whether the link is accepted and configured. Read-only. |

A class is served in one of two ways:

- **Provider-managed.** The provider configures its Operator's native integration — for example, the Percona providers run the PMM agent next to the database. The monitoring extension only checks the destination.
- **Extension-managed.** The provider publishes the monitoring sources of each component in the instance status, and the monitoring extension configures collection — for example, by creating Prometheus Operator `PodMonitor` resources or configuring a log agent.

OpenEverest decides the mode per provider. `kubectl get monitoringclass <name> -o yaml` shows, under `status.providers`, which installed providers are compatible with the class, in which mode, and how disruptive enabling it is.

## Monitoring sources

An extension-managed class can consume one or more source signals:

| Signal | What the provider publishes |
| --- | --- |
| Metrics | OpenMetrics endpoints, with their pod selector, port, path, scheme, TLS and authentication. |
| Connection | Native database endpoints that an agent can connect to, plus the monitoring credential profile. |
| Logs | Container log streams, with their pod selector, container, log types and record format. |

Check the sources for an Instance:

```sh
kubectl get instance orders-db -n demo \
  -o jsonpath='{.status.monitoring.sources}' | jq
```

The provider decides which component types and signals it supports. A monitoring class can require a signal or consume it when a provider publishes it. A provider that lacks a required signal is incompatible with that class.

### Choose when sources run

Metrics and logs have a source policy:

```yaml
spec:
  monitoring:
    sources:
      metrics:
        policy: OnDemand
      logs:
        policy: Always
```

`OnDemand` is the default. Optional exporters or log tailer sidecars run while a destination consumes the signal. `Always` keeps the source available for a collector that OpenEverest does not configure.

A provider can publish logs in two ways:

- `Native` — the component already writes the logs to a container's standard output.
- `Sidecar` — the provider starts a tailer that streams a file-based log, such as a slow or audit log, to a sidecar container's standard output.

Starting or stopping a sidecar can roll the Instance's pods. The class compatibility status reports a rolling restart where the provider knows one is required. Do not enable a sidecar during a restricted maintenance window unless the Instance's maintenance settings permit it.

For a Sidecar log stream, collectors read container logs. The provider never exposes a file path or requires the collector to mount a database volume.

### Log types and sensitive data

A provider names the types in each stream, for example `audit` or `postgresql/pgbackrest`. A type can be marked sensitive. A destination that consumes an unfiltered stream receives the complete container output, including every type carried by that stream. The current contract cannot split a container stream by individual log type.

Check the provider's declarations and the MonitoringClass before sending logs to a destination. Enable only the log types and destination that your security policy permits.

## Install a monitoring extension

Monitoring extensions are installed with Helm, like providers. Find them under **Integrations** in the [Plugin Hub](../extend/hub.md), or browse the [Hub catalog](https://github.com/openeverest/hub/tree/main/extensions/integrations). The catalog entry shows the chart version, prerequisites, compatibility and install command.

For example, to install the Prometheus extension into `openeverest-system` (`everest-system` for an installation upgraded from OpenEverest 1.x), with `<version>` the release the Plugin Hub offers for your OpenEverest:

```sh
helm install monitoring-prometheus \
  oci://ghcr.io/openeverest/charts/monitoring-prometheus \
  --version <version> \
  --namespace openeverest-system
```

Install the prerequisites named by the extension as well. Monitoring extensions connect to an external monitoring system; they do not install a PMM server, Prometheus, Coroot, or VictoriaMetrics backend unless their README explicitly says otherwise.

Check that the class is installed and claimed by its controller:

```sh
kubectl get monitoringclasses
```

```text
NAME   ACCEPTED   AGE
pmm    Accepted   1m
```

## Example: send metrics to PMM

This example sends the metrics and Query Analytics of an instance to a PMM 3 server. It needs the PMM monitoring extension and a provider that supports PMM.

1. In PMM, create a service account with the **Admin** role and a token for it. The providers register database nodes with PMM using this token.

2. Store the token in a Secret in the instance's namespace, under the key `token`:

    ```sh
    kubectl create secret generic pmm-token -n demo --from-literal=token=glsa_...
    ```

3. Create the destination:

    ```yaml
    apiVersion: monitoring.openeverest.io/v1
    kind: MonitoringDestination
    metadata:
      name: pmm-prod
      namespace: demo
    spec:
      classRef:
        name: pmm
      parameters:
        url: https://pmm.example.com
      authentication:
        mode: ServiceAccountToken
        credentialsSecretRef:
          name: pmm-token
    ```

    For a server with a certificate from a private CA, add `tls.ca.secretKeyRef` pointing at the CA bundle.

4. Check that the destination is ready:

    ```sh
    kubectl get monitoringdestination pmm-prod -n demo
    ```

    ```text
    NAME       CLASS   AUTH                  ACCEPTED   READY   VERSION   AGE
    pmm-prod   pmm     ServiceAccountToken   Accepted   Ready   3.8.0     1m
    ```

5. Add the destination to the instance:

    ```yaml
    spec:
      monitoring:
        destinations:
          - name: pmm
            destinationRef:
              name: pmm-prod
    ```

    The `name` identifies the entry within the instance. Some classes accept per-instance settings in `parameters` — for PMM, the resources of the agent container.

:::note

Enabling or disabling monitoring may add or remove an agent or exporter container, which restarts the instance's pods one at a time. If the instance's [maintenance settings](../crd/instance.md#maintenance) do not allow rolling restarts, the change waits for approval and the binding reports `MaintenancePending`.

:::

To stop sending to a destination, remove its entry from the instance.

## Check the status

The instance's `MonitoringConfigured` condition summarizes all its destinations, and `status.monitoring.destinations` shows each one:

```sh
kubectl get instance orders-db -n demo -o jsonpath='{.status.monitoring.destinations}'
```

Each link between an instance and a destination is a `MonitoringBinding`:

```sh
kubectl get monitoringbindings -n demo
```

```text
NAME                  INSTANCE    DESTINATION   CLASS   ACCEPTED   CONFIGURED   AGE
orders-db-pmm-7c9d5   orders-db   pmm-prod      pmm     Accepted   Configured   2m
```

## Troubleshoot monitoring

Each resource reports a condition that tells you where the problem is:

| Resource | Condition | Common reasons |
| --- | --- | --- |
| `MonitoringClass` | `Accepted` — the extension's controller serves the class. | `Pending`: the extension's controller is not running. |
| `MonitoringDestination` | `Accepted` — the destination is valid. | `ClassNotFound`, `InvalidParameters`, `AuthModeUnsupported`, `CredentialsNotFound`, `InvalidCABundle` |
| | `Ready` — the extension reached the server with the credentials. | `Unreachable`, `Unauthorized`, `UnsupportedServerVersion`, `InvalidParameters`, `Pending` |
| `MonitoringBinding` | `Accepted` — the instance's provider can send to this class. | `DestinationNotFound`, `ClassNotAccepted`, `IntegrationUnsupported`, `Incompatible`, `AuthModeUnsupported` |
| | `Configured` — the collection is set up. | `Pending`, `MaintenancePending`, `RenderFailed`, `ApplyFailed`, `AgentNotReady`, `EndpointNotServing`, `ServerTooOld` |

Then check the logs of the monitoring extension's controller and of the instance's provider in the OpenEverest namespace, `openeverest-system` or `everest-system`.

## Access control

With [RBAC](../administer/rbac.md) enabled, users need `read` on `monitoring-destinations` to use a destination in an instance, and `create` or `update` to manage destinations. Creating a destination that references a Secret, or changing the spec of one that does, also needs `use` on that Secret; see [Secrets and credentials](../security/secrets.md). Creating a destination lets the monitoring extension send a Secret from the namespace to the destination's address, so grant it only to users who are trusted with the namespace's Secrets. `monitoring-classes` and `monitoring-bindings` are read-only.

## Monitoring endpoints (removed)

The **Settings** > **Monitoring endpoints** page and the `MonitoringConfig` resource of OpenEverest 1.x don't exist in OpenEverest 2. Use monitoring destinations instead: **Settings** > **Monitoring destinations** in the UI.
