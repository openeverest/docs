# Telemetry

OpenEverest sends anonymous usage data to help the project understand how it is used and decide what to build next. Participation is optional, and you can turn it off at any time. Read the Linux Foundation [privacy policy](https://lfprojects.org/policies/privacy-policy/) to learn more.

The OpenEverest server sends the report to `https://telemetry.openeverest.tech/v2/heartbeat`, an OpenEverest endpoint hosted through Scarf. The first report is sent five minutes after the server starts, and subsequent reports are sent once every 24 hours by default. Telemetry does not block OpenEverest if the collector is unavailable.

Telemetry and metrics use similar inventory data but serve different purposes:

| Feature | Destination | Data shape | Access |
| --- | --- | --- | --- |
| Telemetry | OpenEverest/Scarf by default, or a configured collector | Aggregate installation report with official catalog names | Outbound from the server; opt-out is supported |
| Prometheus metrics | Your Prometheus installation | Per-object series with namespace and object labels | In-cluster authenticated metrics endpoint |

## What is collected

Each report is a JSON object whose values are strings:

| Key | Value |
| --- | --- |
| `event`, `schema_version` | `heartbeat` and the telemetry report schema version. |
| `instance_id` | The UID of the namespace in which OpenEverest is installed. |
| `build_channel`, `openeverest_version`, `contract_version` | The build channel, OpenEverest version and provider contract version. |
| `clusters_total`, `clusters_stale` | The clusters the installation manages and the number excluded because their inventory is older than 48 hours. |
| `providers_distinct`, `providers`, `provider_installations` | The official providers and the number of provider installations. |
| `provider.<name>.instances` | The number of instances managed by a provider. |
| `plugins_total`, `plugin.<name>` | The total number of plugin installations and the official plugins installed. |
| `instances_total`, `instances_ready`, `instances_stalled`, `namespaces_with_instances` | How many instances there are and in what state. |
| `cpu_requested_cores`, `memory_requested_bytes`, `storage_requested_bytes` | The resources the instance specifications request. |
| `backups_succeeded`, `backups_failed`, `restores_total`, `instances_with_backup_storage`, `instances_with_pitr` | Backup and restore usage. |
| `monitoring_classes`, `monitoring_destinations`, `monitoring_bindings`, `backup_classes`, `backup_storage_classes`, `backup_storages` | Monitoring and backup integrations in use. |
| `monitoring_class.<name>`, `backup_storage_class.<name>` | The monitoring and backup storage classes installed. |

Provider, plugin and class names are included only when they are part of the official OpenEverest catalog. Other providers and classes are reported as `custom`; other plugins are included only in `plugins_total`.

The report does not contain namespace, instance, storage or other user-selected resource names. It also does not contain host names, IP addresses, credentials, configuration or database content.

An installation still has a stable `instance_id` so reports from one installation can be counted across heartbeats. It is the UID of the OpenEverest installation namespace, not a database or resource name.

## Turn telemetry off

Telemetry is on by default in OpenEverest releases. Pre-release charts, such as 2.0.0-rc.1, turn it off by default (`telemetry.enabled=false`): set `telemetry.enabled=true` to send reports from one. When the server starts, it logs whether telemetry is on, where it sends the report and how to turn it off.

To turn it off during installation:

```sh
helm install openeverest oci://ghcr.io/openeverest/charts/openeverest \
  --version 2.0.0-rc.1 \
  --namespace openeverest-system \
  --create-namespace \
  --set telemetry.enabled=false
```

Or on an existing installation:

```sh
helm upgrade openeverest oci://ghcr.io/openeverest/charts/openeverest \
  --version 2.0.0-rc.1 \
  --namespace openeverest-system \
  --reset-then-reuse-values \
  --set telemetry.enabled=false
```

The older form `--set telemetry=false` works too.

You can also set the server's `DISABLE_TELEMETRY` environment variable, or the cross-tool [`DO_NOT_TRACK`](https://consoledonottrack.com) variable. Any `DO_NOT_TRACK` value except an empty value, `0` or `false` opts out.

To turn telemetry back on, set `telemetry.enabled=true` and make sure the opt-out environment variables are unset or `false`.

Providers may install Operators that have their own telemetry settings. Check the provider's documentation if you also want to disable telemetry from a provider.

## Inspect and configure reports

To see the exact report, enable dry-run mode. The server then writes the report to its log instead of sending it:

```sh
helm upgrade openeverest oci://ghcr.io/openeverest/charts/openeverest \
  --version 2.0.0-rc.1 \
  --namespace openeverest-system \
  --reset-then-reuse-values \
  --set telemetry.dryRun=true
```

The first report comes five minutes after the server starts:

```sh
kubectl logs -n openeverest-system deploy/openeverest-server \
  --since=10m | grep "Telemetry dry run"
```

Disable dry-run mode by setting `telemetry.dryRun=false`.

If no line appears:

1. Confirm the Helm value is `true`.
2. Confirm the server started after the value changed.
3. Wait at least five minutes.
4. Check that `telemetry.enabled` is true and that `DISABLE_TELEMETRY` or `DO_NOT_TRACK` is not opting out.
5. Inspect the server deployment for unrelated startup or collector errors.

To use your own collector or a proxy, set `telemetry.url`. The collector must accept an unauthenticated HTTP `POST` containing a JSON object of string values:

```yaml
telemetry:
  enabled: true
  url: https://collector.example.com/openeverest
  interval: 24h
  dryRun: false
```

`telemetry.interval` changes how often the report is sent. The minimum interval is `1h`; an empty value uses the default of `24h`.

Changing the destination, interval or dry-run setting does not change the report schema. The schema version changes only when the report keys become incompatible.
