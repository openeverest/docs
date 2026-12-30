# Upgrade OpenEverest

The OpenEverest core and each provider are separate Helm releases with their own versions. You upgrade them separately: first the core, then the providers. See [Upgrade order](../extend/compatibility.md#upgrade-order) for why.

:::warning[Release candidate]

Upgrades between OpenEverest 2 preview releases — Developer Previews, Alphas, Betas and release candidates — are **not supported**. The APIs change between previews without a migration path, so install each preview on a fresh cluster: OpenEverest 2.0.0-rc.1 can't upgrade an earlier preview in place, and the `openeverest-crds` chart refuses to try. To upgrade an OpenEverest 1.x installation to 2, use the migration tool instead: see [Upgrade from OpenEverest v1](from_v1/upgrade_from_v1.md).

The procedure below describes how upgrades work, for patch releases and for future releases.

:::

The commands below use the names of a fresh installation: the namespace `openeverest-system` and the releases `openeverest` and `openeverest-crds`. An installation upgraded from OpenEverest v1 with `openeverest-v1-to-v2` runs in `everest-system` and keeps the name of its v1 Helm release: use those instead.

## Before you upgrade

- Read the [release notes](../release-notes/release_notes_index.md) of the target version, especially the breaking changes.
- Check that every installed provider and other extension has a release that works with the target version. See [Upgrade order](../extend/compatibility.md#upgrade-order).
- Back up your instances. See [Create backups](../backups_and_restore/create_backups.md).
- Check your current releases:

    ```sh
    helm list -n openeverest-system
    ```

## 1. Upgrade the custom resource definitions

Helm installs the CRDs with the OpenEverest chart on the first install only, and never upgrades them, and the OpenEverest chart refuses to upgrade until the CRDs match the target version. Upgrade them first with the `openeverest-crds` chart, installed as its own release:

```sh
helm upgrade --install openeverest-crds oci://ghcr.io/openeverest/charts/openeverest-crds \
  --namespace openeverest-system \
  --version <version> \
  --take-ownership
```

Use the version of the core release you upgrade to. `--take-ownership` requires Helm 3.17 or later. It lets the `openeverest-crds` release adopt the CRDs that the `openeverest` chart installed, or that a release with another name manages. Every CRD carries `helm.sh/resource-policy: keep`, so neither `helm uninstall` nor a release that stops rendering a CRD deletes it.

The `openeverest-crds` chart first checks that the new release can upgrade the one the cluster runs, and refuses before it applies anything when it can't, or when you move to an older release. To go ahead anyway, set `upgrade.acknowledgeUnsupportedFrom` to the release the message names.

## 2. Upgrade the core

```sh
helm upgrade openeverest oci://ghcr.io/openeverest/charts/openeverest \
  --namespace openeverest-system \
  --version <version> \
  --reset-then-reuse-values
```

:::tip

Without `--reset-then-reuse-values`, Helm resets every value you don't pass on the command line to the chart default. `--reset-then-reuse-values` (Helm 3.14 or later) starts from the new chart's defaults and applies the values you set before over them. Don't use `--reuse-values`: it also brings back the previous chart's defaults as if you had set them, so they override the new chart's. Alternatively, pass your complete values file with `-f`.

:::

The chart refuses to upgrade until the CRDs carry the target version. To skip this check, set `upgrade.crdChecks=false` — only do this if you know why it fails. The controller and the server check the CRDs again when they start: on older CRDs, the new pods wait with "Upgrade the CRDs first" in their logs, while the pods that run keep running.

## 3. Upgrade the providers

Upgrade each provider to the newest release that works with the new core. The Plugin Hub offers it, and [Extension compatibility](../extend/compatibility.md#find-the-release-that-works) shows other ways to find it:

```sh
helm upgrade provider-percona-postgresql \
  oci://ghcr.io/openeverest/charts/provider-percona-postgresql \
  --namespace openeverest-system \
  --version <provider-version> \
  --reset-then-reuse-values
```

A provider upgrade can change the components of running instances, for example new default images. Changes that would restart or disrupt an instance are applied according to the instance's maintenance settings.

## 4. Check the result

```sh
kubectl get pods -n openeverest-system
kubectl get providers
kubectl get instances -A
```

Log in to the UI and check that your instances are **Ready**.
