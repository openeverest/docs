# Monitoring extensions

A monitoring extension connects OpenEverest instances to one monitoring technology, such as PMM, Prometheus or VictoriaMetrics. The OpenEverest core contains no monitoring backend: every monitoring technology is added by an extension, in the same way that every data technology is added by a [provider](providers.md).

:::note[Maturity]

Monitoring extensions are new in OpenEverest 2. Each one has its own [maturity level](maturity.md), shown in the Plugin Hub. Check it before you rely on one in production.

:::

## What an extension contains

A monitoring extension is a Helm chart with:

- a cluster-scoped **`MonitoringClass`**, which names the technology, declares the parameters and authentication modes a `MonitoringDestination` of that class accepts, and says how the class is fulfilled;
- a **controller** that claims the class, checks every destination of the class (reachability, credentials, server version), and — for extension-managed classes — configures the collection for each instance.

Users then create `MonitoringDestination`s of the class and reference them from their instances. See [Monitoring](../use/monitoring.md).

## Provider-managed and extension-managed classes

Monitoring is a contract between three parties: the core, the provider of the instance and the monitoring extension.

- **Provider-managed classes** are fulfilled by the provider. The provider declares in `Provider.spec.monitoring.integrations` which operator-native integrations it can render, for example `pmm` with a range of supported agent versions. When an instance sends to a destination of such a class, the provider configures its Operator to run the agent, using the agent image named by the class. The extension only checks destinations.
- **Extension-managed classes** are fulfilled by the extension. The provider declares what each component exposes in `Provider.spec.monitoring.componentTypes`, then publishes the active metrics, connections and logs in `Instance.status.monitoring.sources`. The extension's controller turns those sources into backend configuration, for example one Prometheus `PodMonitor` or log collector rule per component.

The core connects the two: for every instance entry it creates a `MonitoringBinding`, decides whether the provider and the class are compatible and in which mode, and reports the result on the binding and on the instance. Each condition has exactly one writer, and extensions never write `Instance` resources.

## Build a monitoring extension

The `provider-runtime/monitoring` package of the [openeverest repository](https://github.com/openeverest/openeverest) contains the helpers an extension's controller uses to claim a class and to report the status of destinations and bindings. The existing extensions in the [openeverest GitHub organization](https://github.com/openeverest), such as [monitoring-prometheus](https://github.com/openeverest/monitoring-prometheus), are working examples.

A monitoring extension also needs to respect the provider contract:

- declare every `MonitoringClass` it installs and the mode in which each class is fulfilled;
- validate the destination parameters and authentication modes declared by the class;
- write only the status it owns — destination `Ready` and binding `Configured`;
- for an extension-managed class, require only the metrics, connection or log capabilities published by the provider;
- for a provider-managed class, match the operator-native integration and supported agent versions declared by the provider.

The API types and CRD reference are documented in [Monitoring custom resources](../crd/monitoring.md). The foundational API was introduced in [openeverest/openeverest#3440](https://github.com/openeverest/openeverest/pull/3440).

## Expose log sources

Declare logs on each supported Provider component type:

```yaml
spec:
  monitoring:
    componentTypes:
      postgresql:
        metrics: Exporter
        logs:
          source: Sidecar
          types:
            - type: postgresql
            - type: audit
              sensitive: true
```

`source` is `Native` when the engine writes to a container stream already, or `Sidecar` when the provider can run a tailer for file-based logs. The type names are part of the provider contract. Mark sensitive log types so class and destination authors can decide whether to consume them.

The provider's status must describe the active streams:

```yaml
status:
  monitoring:
    sources:
      logs:
        - component: engine
          kind: postgresql
          podSelector:
            openeverest.io/instance: orders-db
          container: engine-logs
          types:
            - audit
          format: Text
          multilineStart: '^[0-9]{4}-[0-9]{2}-[0-9]{2}'
```

`format` is `JSON` for one complete JSON object per line or `Text`. `multilineStart` is an RE2 expression for the first line of a multiline text record and is not valid for JSON.

An extension consumes the complete stream from the selected container. It cannot filter individual records by the `types` list. Treat the whole stream according to its most sensitive type.

The provider-runtime API controls when the provider starts a Sidecar:

- `OnDemand` means the provider runs optional sources while a compatible destination consumes them.
- `Always` means the provider keeps them available for an independently configured collector.

Native container output exists independently of the source policy, but the provider publishes it according to the Instance's contract and the destinations that consume it.

## Require and consume signals

An extension-managed class has two related settings:

- `requires` names capabilities that every compatible provider must have.
- `signals` names optional capabilities the class consumes when they are published.

For a log collector that cannot work without logs:

```yaml
spec:
  extensionManaged:
    requires:
      logs: true
    signals:
      logs: {}
```

For a collector that can collect metrics and can also use logs:

```yaml
spec:
  extensionManaged:
    requires:
      metrics: true
    signals:
      metrics: {}
      logs: {}
```

Do not put logs in `requires` merely because an extension can consume them. Doing so makes providers without logs incompatible.

## Publish to the Hub

Publish the chart to an OCI registry, then add an integration formula at `extensions/integrations/<slug>/` in the [Hub repository](https://github.com/openeverest/hub). A monitoring formula has `metadata.type: integration` and an `integration` block in `spec`:

```yaml
metadata:
  type: integration

spec:
  integration:
    area: monitoring
    monitoring:
      classes: [prometheus]
      executionModes: [ExtensionManaged]
      requires:
        metrics: true
        logs: true
```

| Field | Meaning |
| --- | --- |
| `area` | The integration area. Monitoring is the currently supported area. |
| `classes` | The `MonitoringClass` names installed by the chart. |
| `executionModes` | How the classes are fulfilled: `ProviderManaged`, `ExtensionManaged`, or both. |
| `requires.metrics` | The providers' components must publish metrics endpoints. Use for extension-managed metric collectors. |
| `requires.connection` | The providers must publish connection endpoints and accept pod annotations. Use for external agents that discover database connections. |
| `requires.logs` | The providers must publish container log streams. Use when the integration cannot operate without logs. |
| `nativeIntegration` | The operator-native integration name required by a provider-managed class, matched against `Provider.spec.monitoring.integrations`. |

Declare the chart, version, and Helm release settings under `spec.artifacts` and `spec.install`, and put external services — for example a PMM server or Prometheus Operator — in `spec.install.prerequisites`. The Hub formula describes discovery and installation; the external monitoring system is not part of the extension's controller chart.

The [monitoring formulas in the Hub](https://github.com/openeverest/hub/tree/main/extensions/integrations) are working examples. See [Plugin Hub](hub.md#publishing-an-extension) for the complete publishing flow.
