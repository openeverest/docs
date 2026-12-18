# What's new in OpenEverest 2.0.0 Alpha 2

This Alpha adds permission-aware UI behavior, inventory metrics and rebuilt telemetry, provider-published log sources, and CSI volume snapshot backups.

## Release highlights

### RBAC works across the UI and API

The UI now asks the OpenEverest API whether the current user may perform an operation. It hides denied actions, opens forms that need additional field permissions, and shows structured authorization errors at the field or request that needs attention. The API still checks every request; controls shown in the UI are not an authorization boundary.

Administrators and clients can inspect the same contract:

- `GET /v1/whoami` identifies the current user, groups, roles and the number of policy rules that apply.
- `POST /v1/self-access-reviews` checks one or more API operations before the UI renders an action or form.
- `GET /v1/authorization/revision` returns an opaque authorization revision. Authenticated responses carry the same value in `Everest-Authz-Revision`.
- `dryRun=Authorization` checks the permissions for a write without running validation or persisting the object.
- A denied write returns all missing grants that the server can name, including permissions required by referenced objects.

An Instance that explicitly names a storage class now requires `read` on the corresponding `storage-classes` resource. Cross-instance restores require `read-connection` on the source Instance.

See [Role-based access control](../administer/rbac.md).

### OpenEverest inventory metrics and rebuilt telemetry

The controller exposes Prometheus metrics at its authenticated `/metrics` endpoint. The inventory covers providers, plugins and classes, instances and their conditions, requested resources, monitoring destinations, backup storages, backups, restores and point-in-time recovery availability. The Helm chart can create a ServiceMonitor, and the chart creates a ClusterRole for a Prometheus service account. The API server serves its own metrics the same way, over HTTPS to scrapers that the Kubernetes API authenticates and authorizes, when enabled with the chart's `server.metrics` values ([#3902](https://github.com/openeverest/openeverest/pull/3902)).

The metrics include namespace, Instance and storage names. Restrict access to the endpoint accordingly.

Telemetry now uses the same inventory model as the metrics. Reports contain aggregate installation, provider, extension, instance, backup and monitoring counts. Resource names, host names, credentials, configuration and database content are not included. Telemetry can be disabled, written to the server log for inspection, sent to another collector, or run at a different interval.

See [OpenEverest metrics](../reference/metrics.md) and [Telemetry](../reference/telemetry.md).

### Providers can publish logs to monitoring extensions

A provider can now declare whether a component exposes logs through the container's normal output or through a sidecar that streams file-based logs. The provider publishes each active stream in `Instance.status.monitoring.sources.logs`.

A stream identifies its component, pod selector, container, log types, format and optional multiline pattern. Monitoring extensions can declare that they require logs, alongside metrics or database connections. `spec.monitoring.sources.logs.policy` can be:

- `OnDemand` — start optional sidecar sources only while a destination consumes logs;
- `Always` — keep the streams available for a collector that OpenEverest does not configure.

Enabling a sidecar can restart the Instance's pods. Support depends on both the provider and the monitoring extension.

See [Monitoring](../use/monitoring.md) and [Monitoring extensions](../extend/monitoring-extensions.md).

### Backup classes can use CSI volume snapshots

A `BackupClass` can now target CSI VolumeSnapshots instead of, or in addition to, a `BackupStorage`.

Configure snapshots under `Instance.spec.backup.volumeSnapshot`, then create a `Backup` with `spec.volumeSnapshot: {}`. The class decides whether an Instance may select a `VolumeSnapshotClass`; otherwise the CSI driver uses its default class.

```yaml
spec:
  backup:
    enabled: true
    classRef:
      name: <snapshot-capable-class>
    volumeSnapshot:
      className: <volume-snapshot-class> # optional
      schedules:
        - name: hourly-snapshots
          enabled: true
          cron: "0 * * * *"
```

A `Backup` selects exactly one target: `storageRef` or `volumeSnapshot`. Snapshot backups are kept by the cluster's CSI snapshot implementation and are not written to a `BackupStorage`. They do not support external import, point-in-time recovery or backup-time class parameters.

Snapshot behavior depends on the provider, its BackupClass, the Kubernetes CSI snapshot implementation and the selected VolumeSnapshotClass.

See [Create backups](../backups_and_restore/create_backups.md) and [Backups and restores](../crd/backups.md).

## Behavior changes

### RBAC

- Instance creation, update and related operations are described by an operation-level authorization table. The UI and API use the same requirements.
- Explicit storage class selection requires `storage-classes, read`.
- Cross-instance restores require `read-connection` on the source Instance.
- Policy validation rejects extended globs and object paths with the wrong number of segments.
- `/v1/permissions` is removed. Use `/v1/whoami` for identity diagnostics and `/v1/self-access-reviews` for operation checks.
- The old authorization event on the lifecycle event stream is removed. API clients should use the authorization revision endpoint or `Everest-Authz-Revision` response header.
- Plugin proxy requests are authenticated, and delegated plugin tokens are limited to typed plugin operations.

### Backups

- `BackupClass.spec.backupStorageClasses` is optional for a snapshot-only class. A class must declare at least one BackupStorageClass, volume snapshot support, or both.
- `Backup.spec` requires exactly one of `storageRef` and `volumeSnapshot`.
- Snapshot schedules and storage-backed schedules must use unique schedule names across the Instance.
- External backups and backup imports still require a `BackupStorage`.
- PITR restores outside the source storage's restorable window are rejected.

### Monitoring

- The provider monitoring contract now includes logs as a signal alongside metrics and connections.
- A class can require log streams through its source requirements.
- Native container logs and sidecar-streamed file logs are published through the same Instance status field.

### API and CLI

- Writes that support dry run accept `dryRun=Authorization` for permission-only checks.
- Event streams close when the access token expires.
- The API server refuses to start when `ACCESS_TOKEN_TTL` is below one second, and a token without an expiry is rejected with `401` ([#3840](https://github.com/openeverest/openeverest/pull/3840)).
- Each user can hold at most `EVENT_STREAMS_PER_USER` event streams at once on each API server replica (default `5`). Above that, opening a stream returns `429` with `Retry-After` ([#3950](https://github.com/openeverest/openeverest/pull/3950)).
- Unknown clusters are rejected instead of being treated as the cluster named `main`.
- `everestctl` uses `-o/--output` instead of the removed `--json` and `--yaml` flags.
- The v1 lifecycle commands are hidden in a v2 CLI build.

## Additional changes

### Added

- OpenEverest did not expose its managed inventory to Prometheus. The controller now reports inventory state and conditions from its authenticated `/metrics` endpoint ([#3751](https://github.com/openeverest/openeverest/pull/3751)).
- v2 telemetry still counted v1 `DatabaseCluster` objects and mostly reported only the version. It now derives aggregate reports from the same inventory as the metrics and supports opt-out, a custom collector, an interval and dry-run mode ([#3752](https://github.com/openeverest/openeverest/pull/3752)).
- Backup classes could not offer CSI volume snapshots and object storage as separate choices on the same Instance. Backup classes, Instances and Backups can now select either target, while classes may support both ([#3753](https://github.com/openeverest/openeverest/pull/3753)).
- The monitoring contract described metrics and connections but had no standard way for a provider to advertise logs, especially file-based logs that need a sidecar. Providers can now publish native or sidecar log streams, and compatible monitoring extensions can declare and consume them ([#3756](https://github.com/openeverest/openeverest/pull/3756)).
- Clients had no shared contract for checking the permissions behind an API operation or detecting policy changes. Operations now declare their authorization requirements, clients can inspect identity and ask self-access reviews, and responses expose an authorization revision ([#3848](https://github.com/openeverest/openeverest/pull/3848), [#3854](https://github.com/openeverest/openeverest/pull/3854), [#3855](https://github.com/openeverest/openeverest/pull/3855), [#3856](https://github.com/openeverest/openeverest/pull/3856)).
- A user could discover missing permissions only after submitting a write, and a 403 did not identify every missing grant. `dryRun=Authorization` now preflights a write, and denials include structured, field-specific causes ([#3857](https://github.com/openeverest/openeverest/pull/3857), [#3846](https://github.com/openeverest/openeverest/pull/3846)).
- The UI could show actions that the API would reject and did not refresh when policies changed. It now checks the same authorization contract, hides denied actions, maps errors to form fields and refreshes permission decisions ([#3898](https://github.com/openeverest/openeverest/pull/3898)).
- Providers had no standard API for stopping a supported Instance without deleting it. Providers can now implement start and stop behavior controlled through `spec.lifecycle.runPolicy` ([#3591](https://github.com/openeverest/openeverest/pull/3591)).
- Independently versioned OpenEverest and provider builds had no reliable way to declare which core/provider contract versions worked together. Core CRDs now publish the supported contract window, and providers can validate their compatibility before accepting workloads ([#3700](https://github.com/openeverest/openeverest/pull/3700), [#3703](https://github.com/openeverest/openeverest/pull/3703)).
- Providers needed custom UI code for ordinary string maps and scalar lists. The UI generator now renders key/value maps and ordered lists of text, numbers or select values from the provider schema ([#3566](https://github.com/openeverest/openeverest/pull/3566), [#3766](https://github.com/openeverest/openeverest/pull/3766)).
- The create wizard only offered cluster-scoped presets, although a namespace-scoped `InstancePreset` can pin namespace references such as backup storages and monitoring destinations. The wizard now also offers the presets of the selected namespace ([#3683](https://github.com/openeverest/openeverest/pull/3683)).

### Changed and improved

- Permission-aware pages could require many individual reviews and could not decide whether an action was available before an object was selected. Reviews can now be batched and limited per user, and return `all`, `some` or `none` for an unbound scope without listing objects ([#3849](https://github.com/openeverest/openeverest/pull/3849), [#3853](https://github.com/openeverest/openeverest/pull/3853), [#3861](https://github.com/openeverest/openeverest/pull/3861), [#3966](https://github.com/openeverest/openeverest/pull/3966)).
- A review could omit permissions required by an exact preset copy or by references stored in that preset. Preset review answers now evaluate every authorization path and list the additional grants required by the referenced objects ([#3860](https://github.com/openeverest/openeverest/pull/3860), [#3900](https://github.com/openeverest/openeverest/pull/3900)).
- A policy could grant access to objects in a namespace that the subject could not list, producing rules that appeared valid but were unusable. Policy validation now warns about those inaccessible namespace scopes ([#3925](https://github.com/openeverest/openeverest/pull/3925)).
- Installers could start OpenEverest without default accounts, RBAC policy or settings when they did not generate those resources. Startup now creates only missing defaults and preserves values that already exist ([#3758](https://github.com/openeverest/openeverest/pull/3758)).
- Monitoring integration charts did not identify the OpenEverest contract they were built against. Charts now carry a contract-version stamp so release tooling and installers can detect incompatible integrations ([#3739](https://github.com/openeverest/openeverest/pull/3739)).
- `helm upgrade` replaced the CRDs of any installed release, even one the new release can't upgrade in place. The `everest-crds` chart now refuses such an upgrade before applying anything ([helm-charts#166](https://github.com/openeverest/helm-charts/pull/166)).
- The Plugin Hub installed any extension release, even one built for another OpenEverest. It now checks a release against the installed OpenEverest before installing it, and offers the newest release that works with it ([plugin-hub#36](https://github.com/openeverest/plugin-hub/pull/36)).
- Nothing stopped a provider built for another OpenEverest contract from starting. Providers built with the updated provider-runtime now stay unready until the installed core supports their contract, or an acknowledgement permits it ([#3731](https://github.com/openeverest/openeverest/pull/3731)).
- `everestctl` used separate, inconsistent flags for JSON and YAML output. Scripts must now select machine-readable output with `-o/--output`, for example `-o json` or `-o yaml`; default human-readable output is unchanged ([#3642](https://github.com/openeverest/openeverest/pull/3642)).

### Fixed

- A point-in-time restore outside the provider's restorable window could be accepted and take an existing database down. Restore creation now rejects times before or after the published window, or while the window is unavailable ([#3798](https://github.com/openeverest/openeverest/pull/3798)).
- A user with Instance creation permission could be denied when copying an exact preset if a referenced object was not directly readable, even though the preset path should permit that copy. Authorization now falls back to the exact-preset path without allowing customized copies ([#3563](https://github.com/openeverest/openeverest/pull/3563), [#3900](https://github.com/openeverest/openeverest/pull/3900)).
- Backup and Restore event checks were keyed to the event object's name instead of consistently following the same permissions as the owning Instance. Events are now authorized through their owner, with backup-storage and namespace-wide checks for external backups ([#3836](https://github.com/openeverest/openeverest/pull/3836)).
- Signing in from a protected URL could discard the original path and send the user to the default database page. Credential and SSO login now preserve a sanitized same-application deep link until authentication completes ([#3661](https://github.com/openeverest/openeverest/pull/3661)).
- The namespace endpoint included OpenShift's reserved platform namespaces, cluttering the UI and client lists with roughly 70 system namespaces. It now filters `openshift` and `openshift-*` while preserving names that merely contain `openshift` ([#3734](https://github.com/openeverest/openeverest/pull/3734)).
- Plugin status updates replaced the full conditions list from a stale read, so one controller could erase or roll back conditions owned by another. The controller now server-side-applies only its own conditions, allowing other writers to retain theirs ([#3744](https://github.com/openeverest/openeverest/pull/3744)).
- A quantity entered in the Instance wizard summary could be interpreted in the wrong base unit; for example, `6 Gi` could appear as a very small scientific-notation value. Form values are now formatted in the field's declared unit while API values keep their existing conversion behavior ([#3826](https://github.com/openeverest/openeverest/pull/3826)).

## Known limitations

- Install Alpha 2 on a fresh cluster. `helm upgrade` of the `everest-crds` chart refuses to upgrade Alpha 1 in place, and there is no upgrade path from OpenEverest 1.x yet. Back up your databases, [uninstall Alpha 1, including its CRDs](../uninstall/uninstall_everest_helm.md), then install Alpha 2. Removing the CRDs deletes every Instance.
- Provider, integration and OpenEverest charts are versioned independently. Install provider and integration releases built for Alpha 2; the Plugin Hub shows older releases as "Compatibility not declared".
- A core capability does not guarantee provider support. Check the installed `BackupClass` for snapshot support and the installed Provider and `MonitoringClass` for log-source support.
- Volume snapshot availability depends on the Kubernetes distribution, CSI driver, snapshot CRDs, controller and VolumeSnapshotClass.
- UI support for snapshot backup creation is not part of this release-note claim. Snapshot workflows must be confirmed against the released provider and UI.

## Install

OpenEverest 2 is installed with Helm:

```bash
helm repo add openeverest https://openeverest.github.io/helm-charts/
helm repo update
helm install everest-core openeverest/openeverest \
  --devel --version "2.0.0-alpha.2" \
  --namespace everest-system --create-namespace
```

Install providers and monitoring extensions from the [Plugin Hub](../extend/hub.md). It checks each release against the installed OpenEverest before installing it. These provider releases are built for Alpha 2: Percona Server for MongoDB 0.7.0, Percona XtraDB Cluster 0.6.0, Percona Distribution for PostgreSQL 0.8.0, Percona Server for MySQL 0.4.0, Altinity ClickHouse 0.5.0 and Valkey 0.3.0. Releases built before Alpha 2 show "Compatibility not declared".

## Full changelog

https://github.com/openeverest/openeverest/compare/v2.0.0-alpha.1...v2.0.0-alpha.2
