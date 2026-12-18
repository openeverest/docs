# What's new in OpenEverest 2.0.0 Alpha 2

:::warning[Alpha — not for production]

Features and APIs can still change before General Availability. Install on a fresh cluster with providers and extensions built for this release.

:::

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

The controller exposes Prometheus metrics at its authenticated `/metrics` endpoint. The inventory covers providers, plugins and classes, instances and their conditions, requested resources, monitoring destinations, backup storages, backups, restores and point-in-time recovery availability. The Helm chart can create a ServiceMonitor, and the chart creates a ClusterRole for a Prometheus service account.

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
- Unknown clusters are rejected instead of being treated as the cluster named `main`.
- `everestctl` uses `-o/--output` instead of the removed `--json` and `--yaml` flags.
- The v1 lifecycle commands are hidden in a v2 CLI build.

## Additional changes

### Added

- OpenEverest inventory metrics on the controller's `/metrics` endpoint ([#3751](https://github.com/openeverest/openeverest/pull/3751)).
- Inventory-based telemetry and a configurable collector, interval and dry-run mode ([#3752](https://github.com/openeverest/openeverest/pull/3752)).
- CSI volume snapshot backup targets in BackupClasses, Instances and Backups ([#3753](https://github.com/openeverest/openeverest/pull/3753)).
- The logs signal in the provider monitoring contract ([#3756](https://github.com/openeverest/openeverest/pull/3756)).
- Operation-level authorization declarations, who-am-I, self-access reviews and authorization revisions ([#3848](https://github.com/openeverest/openeverest/pull/3848), [#3854](https://github.com/openeverest/openeverest/pull/3854), [#3855](https://github.com/openeverest/openeverest/pull/3855), [#3856](https://github.com/openeverest/openeverest/pull/3856)).
- Authorization checks before API writes and structured 403 causes ([#3857](https://github.com/openeverest/openeverest/pull/3857), [#3846](https://github.com/openeverest/openeverest/pull/3846)).
- RBAC-aware UI controls, field errors and live permission refresh ([#3898](https://github.com/openeverest/openeverest/pull/3898)).
- Stopping and starting Instances through `spec.lifecycle.runPolicy`, for providers that support it ([#3591](https://github.com/openeverest/openeverest/pull/3591)).
- Core contract versions and provider compatibility checks ([#3700](https://github.com/openeverest/openeverest/pull/3700), [#3703](https://github.com/openeverest/openeverest/pull/3703)).
- Scalar-list and key/value-map field types in the UI generator ([#3566](https://github.com/openeverest/openeverest/pull/3566), [#3766](https://github.com/openeverest/openeverest/pull/3766)).

### Changed and improved

- RBAC review requests are batched, rate-limited and can report scope decisions for actions whose object is not selected yet ([#3849](https://github.com/openeverest/openeverest/pull/3849), [#3853](https://github.com/openeverest/openeverest/pull/3853), [#3861](https://github.com/openeverest/openeverest/pull/3861), [#3966](https://github.com/openeverest/openeverest/pull/3966)).
- Review answers account for preset copies and the permissions required by their references ([#3860](https://github.com/openeverest/openeverest/pull/3860), [#3900](https://github.com/openeverest/openeverest/pull/3900)).
- Policy validation reports rules that cannot be used in namespaces the subject cannot read ([#3925](https://github.com/openeverest/openeverest/pull/3925)).
- The controller creates missing installation defaults at startup ([#3758](https://github.com/openeverest/openeverest/pull/3758)).
- Integration charts carry the OpenEverest contract version ([#3739](https://github.com/openeverest/openeverest/pull/3739)).
- New providers can be held until the installed OpenEverest core supports their contract ([#3731](https://github.com/openeverest/openeverest/pull/3731)).
- `everestctl` output is selected with `-o/--output` ([#3642](https://github.com/openeverest/openeverest/pull/3642)).

### Fixed

- PITR restores outside the restorable window were accepted ([#3798](https://github.com/openeverest/openeverest/pull/3798)).
- Policy checks on presets could miss reference permissions ([#3563](https://github.com/openeverest/openeverest/pull/3563), [#3900](https://github.com/openeverest/openeverest/pull/3900)).
- Backup and restore event authorization did not consistently use the owning Instance ([#3636](https://github.com/openeverest/openeverest/pull/3636)).
- A deep link was lost after sign-in ([#3661](https://github.com/openeverest/openeverest/pull/3661)).
- OpenShift system namespaces were listed ([#3734](https://github.com/openeverest/openeverest/pull/3734)).
- Plugin status conditions were not applied with server-side apply ([#3744](https://github.com/openeverest/openeverest/pull/3744)).
- The instance form displayed the quantity unit on the wrong part of a field ([#3826](https://github.com/openeverest/openeverest/pull/3826)).

## Known limitations

- Install Alpha 2 on a fresh cluster. There is no supported upgrade path between Alpha releases or from OpenEverest 1.x yet.
- Provider, integration and OpenEverest charts are versioned independently. Install releases that advertise compatibility with Alpha 2.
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

Install providers and monitoring extensions from the [Plugin Hub](../extend/hub.md). Select versions that declare compatibility with OpenEverest `2.0.0-alpha.2`.

## Full changelog

https://github.com/openeverest/openeverest/compare/v2.0.0-alpha.1...v2.0.0-alpha.2
