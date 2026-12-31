# What's new in OpenEverest 2.0.0 Release Candidate 1

This release candidate is the first OpenEverest 2 release that can upgrade an OpenEverest 1.x installation in place, and the first with the names and API version we plan to ship as 2.0.0: every API group is now `v1`, core's objects are named `openeverest-*`, and the CLI is called `openeverest`.

:::warning[Release candidate — not for production]

RC 1 is for testing OpenEverest 2.0.0 before its release. 2.0.0, the first OpenEverest 2 release for production use, follows once the release candidates have been tested. Install RC 1 on a fresh cluster: it can't upgrade Alpha 2 in place, and its API, names and Helm values changed throughout. See [Behavior changes](#behavior-changes).

:::

New to OpenEverest? Start with the [Quickstart](../quick-install.md).

## Release highlights

### Upgrade from OpenEverest 1.x in place

`openeverest-v1-to-v2`, a tool attached to this release, upgrades an OpenEverest 1.17 or later installation to OpenEverest 2 in place. Databases keep running and keep their data: the tool replaces v1's control plane with v2's, then hands each MongoDB, MySQL (PXC) and PostgreSQL database over to the v2 provider for its engine.

- `assess` reports what blocks the upgrade and how to fix it in v1.
- `plan` changes nothing. It lists, for each database, which pods restart and why, and writes the v2 objects it will create for you to review.
- `switch` replaces the control plane, carrying over accounts, the JWT key, settings, RBAC policy, backup storages, schedules and point-in-time recovery. `rollback` returns to v1 until the first database is adopted.
- `adopt` hands each database over, one at a time, and converts v1's backups so v2 can restore them. `finalize` then removes what is left of v1.

Each database restarts once when v2 adopts it. v2 can't recover a database to a point in time before its adoption, nor until its first backup under v2. Migrated installations keep running in `everest-system`.

See [Upgrade from OpenEverest v1](../upgrade/from_v1/upgrade_from_v1.md) and its [known issues](../upgrade/from_v1/known_issues.md).

### The 2.0.0 API

Every kind has been through an API review, and every API group is served as `v1`: `core.openeverest.io/v1`, `backup.openeverest.io/v1`, `monitoring.openeverest.io/v1` and the rest. The review bounded every string, list and map in the CRDs, replaced booleans that would need a third value with enums, made `Backup` and `Restore` specs immutable, and moved validation that clients used to discover at reconcile into the CRDs.

`kubectl get openeverest` now lists every OpenEverest object in a namespace, and each kind has printer columns.

Fixed names freeze at GA too, so they changed now: core's objects are `openeverest-*` (`openeverest-server`, `openeverest-controller-manager`, …), fresh installs default to the `openeverest-system` namespace, finalizers and markers live under `openeverest.io` domains, HTTP headers are `OpenEverest-*`, clients and extensions read one `OPENEVEREST_*` environment variable vocabulary, and a Provider is named after its engine (`percona-postgresql`, not `provider-percona-postgresql`).

### The `openeverest` CLI

The v2 CLI is now `openeverest`, released with core for Linux, macOS and Windows. `everestctl` stays the CLI of OpenEverest 1.x.

- Install, upgrade and uninstall OpenEverest with Helm, Argo CD or Flux: `install`, `upgrade`, `uninstall`, `namespaces` and `status` are gone.
- The CLI finds its kubeconfig as `kubectl` does, and finds core by `--openeverest-namespace` rather than by listing Helm releases, so it works on installs made by Argo CD or Flux.
- It warns when the server is outside the range of versions it supports, refuses to write through kubeconfig to a server outside that range, and tells you to use `everestctl` when it reaches OpenEverest 1.x.
- `instance create` applies the provider's default preset.

### A signed core chart, and installs that refuse what they can't run

The core Helm chart now lives in this repository and is released with core: to the Helm repository at `https://openeverest.io/openeverest` and, signed with cosign, to `oci://ghcr.io/openeverest/charts/openeverest`. Its values are the public API they become at GA: a values schema refuses misspelt or removed keys, the keys are consistent between the server and the controller, and the CRDs come in their own `openeverest-crds` chart.

Core also refuses to run where it would damage what's there: next to OpenEverest 1.x, on CRDs older than it needs, or over a release it can't upgrade in place, also when the chart is applied without hooks, as with `helm template | kubectl apply` or Flux.

### Hardened sign-in and plugin identity

- Passwords are stored as PBKDF2-SHA256 hashes. The initial admin password is in its own Secret, `openeverest-initial-admin-password`, which changing the password deletes.
- API tokens look like `openeverest_pat_…`, with a checksum, so secret scanners can find a leaked one and the server refuses a mistyped one without a lookup.
- Every JWT the server signs names its issuer, audience and kind.
- A daemon plugin declares the API access its workload needs, and exchanges its ServiceAccount token for a workload JWT limited to that access.

## Behavior changes

### Installation

- Fresh installs use the `openeverest-system` namespace, the release name `openeverest` and the Helm repository `https://openeverest.io/openeverest`. The `openeverest/helm-charts` repository now releases OpenEverest 1.x only.
- Upgrade the CRDs with the `openeverest-crds` chart before the core chart.
- Many chart values were renamed or removed, and the schema refuses unknown ones. See the [chart README](https://github.com/openeverest/openeverest/blob/v2.0.0-rc.1/charts/openeverest/README.md).
- The version-service settings, which pointed at `check.percona.com`, are removed: providers publish their engine versions.
- The bundled Plugin Hub finds the server by itself, and the chart refuses a render where it can't.

### API

- Every group is `v1`. Clients and manifests that name `v1alpha1` must change; there is no conversion.
- `spec.components.<name>.storage.size` is required for persistent storage, and shape fields can't be removed from an existing Instance. An Instance name must be an RFC 1035 label, and component names are validated.
- The topology of an Instance is pinned once set; a change of `storage.type` is refused at reconcile.
- `Backup.status.size` is a quantity. The retention and recovery target enums are PascalCase. `ComponentVersion.deprecated` is a `stage` enum, and `ConnectionTLS.required` is a `mode` enum.
- BackupClass capability booleans are enums, and `spec.instanceConstraints` is removed.
- `Plugin.spec.enabled` is `spec.state` (`Enabled`/`Disabled`), `spec.backend.credentialsSecretRef` and `spec.cli` are removed, and external URLs must be `https`.
- Presets refuse Instance-only and namespaced fields, and no longer get the Instance spec's defaults.
- The `InstalledExtension` CRD is removed. Install and remove extensions with Helm or the Plugin Hub.
- The headers are `OpenEverest-Delegated-Token`, `OpenEverest-Authz-Revision` and `OpenEverest-Client-Precheck`.

### For provider and plugin developers

- Core is split into Go modules: `github.com/openeverest/openeverest/api/v2`, `client/v2`, `provider-runtime/v2` and `backupstorageclasses/v2`. provider-sdk moved into this repository as `provider-sdk/v2` and is released with core. Run `provider-sdk migrate` from a provider's module root: it rewrites the imports, the `v1alpha1` API references in code, manifests, charts and tests, and the lines every scaffolded repository shares.
- provider-runtime no longer depends on any storage class: `Context.BackupStorageS3` and `controller.NewS3Client` are removed.
- Objects provider-runtime creates for an Instance carry `core.openeverest.io/instance` instead of `app.kubernetes.io/instance`, which made Argo CD treat them as part of an Application named after the database.
- provider-runtime refuses to take over an object the Instance doesn't control, and `Apply` takes `WithoutOwner()` for an object it must manage without owning, such as a database kept on Instance deletion.
- A provider must declare a `defaultTopology` that has a form. The UI preselects it, and the provider runs it for an Instance that names no topology.
- The plugin runtime global, design-token CSS variables and storage keys are renamed, the UI packages are `@openeverest/*`, and the `extensionCatalog` extension point is `providerCatalog`. Plugins build with `@openeverest/plugin-theme` 0.2.0.
- Extensions are told where core is through the Helm values `openeverest.url` and `openeverest.namespace`, or `OPENEVEREST_URL` and `OPENEVEREST_NAMESPACE`.

## Additional changes

### Added

- The UI didn't show maintenance that waits for approval, such as an operator upgrade. The instance list and page now show it with its impact, and owners can review and approve it ([#4054](https://github.com/openeverest/openeverest/pull/4054)).
- The overview showed only the requested storage size. It now shows the size each component provisioned, which a provider publishes in status, and the form can return to it ([#4115](https://github.com/openeverest/openeverest/pull/4115), [#4311](https://github.com/openeverest/openeverest/pull/4311), [#4309](https://github.com/openeverest/openeverest/pull/4309), [#4310](https://github.com/openeverest/openeverest/pull/4310)).
- Providers had no way to name the topology a new Instance gets. `defaultTopology` sets it, the wizard and overview use it, and the CLI says which components are unset ([#3996](https://github.com/openeverest/openeverest/pull/3996), by @VijetaPriya47; [#4130](https://github.com/openeverest/openeverest/pull/4130)).
- The UI took a provider's name and icon from the Plugin Hub. A Provider now publishes its display name, description, vendor and icon, and the UI reads them ([#4071](https://github.com/openeverest/openeverest/pull/4071), [#4281](https://github.com/openeverest/openeverest/pull/4281), [#4074](https://github.com/openeverest/openeverest/pull/4074)).
- The inventory metrics had no ready-made view. An importable Grafana dashboard shows the fleet, providers, Instances, requested resources, health and backup age ([#3995](https://github.com/openeverest/openeverest/pull/3995)).
- The plugin npm packages had no release process. A manual workflow publishes them through npm trusted publishing, with provenance ([#4361](https://github.com/openeverest/openeverest/pull/4361), [#4379](https://github.com/openeverest/openeverest/pull/4379)).

### Changed and improved

- The chart granted the server and the controller more than they use. It now grants only what they need, and the controller caches only the Secrets OpenEverest defines ([#4335](https://github.com/openeverest/openeverest/pull/4335), [#4386](https://github.com/openeverest/openeverest/pull/4386)).
- The chart's certificates named fixed Services. Their SANs now follow the rendered Service names and namespace ([#4292](https://github.com/openeverest/openeverest/pull/4292)).
- The chart renders its settings objects from values on every upgrade, and keeps an object whose values are removed ([#4336](https://github.com/openeverest/openeverest/pull/4336)).
- When a provider release's new validation rules reject an existing Instance, the provider now keeps applying the last generation it accepted, and reports the error ([#4099](https://github.com/openeverest/openeverest/pull/4099)).
- Instance pages moved under `/instances` ([#4040](https://github.com/openeverest/openeverest/pull/4040)).
- Every code generation target is named `generate`, and `make gen` is gone ([#4186](https://github.com/openeverest/openeverest/pull/4186)).
- Shape defaults, such as replicas, topology and proxy type, are frozen until 2.1, so a provider release can't silently reshape running databases ([#4090](https://github.com/openeverest/openeverest/pull/4090)).

### Fixed

- Saving a backup schedule or enabling point-in-time recovery left backups off. Both now turn backups on ([#4395](https://github.com/openeverest/openeverest/pull/4395)).
- Removing unused storages also removed one with point-in-time recovery enabled ([#4073](https://github.com/openeverest/openeverest/pull/4073), by @jahnavigajjala-3).
- An edit made at the same time as another one was lost, and a conflicting edit left the form stuck. Concurrent edits are now kept, and the form recovers ([#4067](https://github.com/openeverest/openeverest/pull/4067), [#4128](https://github.com/openeverest/openeverest/pull/4128)).
- SSO sign-in could be undone on the callback page, or stay on it ([#4033](https://github.com/openeverest/openeverest/pull/4033), [#4087](https://github.com/openeverest/openeverest/pull/4087)).
- Editing a section of an Instance without a topology, or turning a toggled section off, sent the wrong values ([#4053](https://github.com/openeverest/openeverest/pull/4053), [#4328](https://github.com/openeverest/openeverest/pull/4328)).
- Instance actions of one provider's plugin appeared on every provider's Instances ([#4029](https://github.com/openeverest/openeverest/pull/4029)).
- A backup import listed an Instance's own backups a second time ([#4006](https://github.com/openeverest/openeverest/pull/4006), by @Drix10).
- An RBAC policy PATCH that named no resource version failed on a conflict instead of being retried ([#4346](https://github.com/openeverest/openeverest/pull/4346)).
- `kubebuilder create api` and `create webhook` failed in a scaffolded provider ([#4350](https://github.com/openeverest/openeverest/pull/4350)).

## Known limitations

- Install RC 1 on a fresh cluster. Back up your databases, [uninstall Alpha 2, including its CRDs](../uninstall/uninstall_everest_helm.md), then install RC 1. Removing the CRDs deletes every Instance.
- Install provider and integration releases built for RC 1. A release built for Alpha 2 stays unready on it, as its contract version isn't one RC 1 serves.
- Upgrading from OpenEverest 1.x can't handle backups in Azure Blob Storage, PMM 2 monitoring or split-horizon DNS yet. See the [known issues](../upgrade/from_v1/known_issues.md) before you upgrade.

## Install

```bash
helm install openeverest oci://ghcr.io/openeverest/charts/openeverest \
  --version 2.0.0-rc.1 \
  --namespace openeverest-system --create-namespace
```

Or add the Helm repository, under another alias if `openeverest` already names OpenEverest 1.x's repository:

```bash
helm repo add openeverest https://openeverest.io/openeverest
helm repo update
helm install openeverest openeverest/openeverest \
  --devel --version "2.0.0-rc.1" \
  --namespace openeverest-system --create-namespace
```

Install providers and monitoring extensions from the [Plugin Hub](../extend/hub.md). Provider releases built for RC 1 follow in the coming days: Percona Server for MongoDB 0.8.0, Percona XtraDB Cluster 0.7.0, Percona Distribution for PostgreSQL 0.10.0, Percona Server for MySQL 0.5.0, Altinity ClickHouse 0.7.0 and Valkey 0.4.0. Until they are out, the Plugin Hub offers no provider release that runs on RC 1, and `openeverest-v1-to-v2 assess` reports the upgrade as blocked.

Download `openeverest` and `openeverest-v1-to-v2` for your platform from the assets below. Each comes with SHA-256 checksums and a build provenance attestation, which `gh attestation verify <file> --repo openeverest/openeverest` checks.

## Thanks to our contributors

Thanks to everyone who contributed to this release, and welcome to our first-time contributors @ditahkk, @Drix10, @jahnavigajjala-3 and @kr-subh.

## Full changelog

https://github.com/openeverest/openeverest/compare/v2.0.0-alpha.2...v2.0.0-rc.1
