# Install with Argo CD

You can manage OpenEverest, its providers and your database instances with [Argo CD](https://argo-cd.readthedocs.io/). This page shows a setup for OpenEverest `2.0.0` and the Percona Server for MongoDB provider.

The setup uses four Argo CD Applications, synced in order:

| Wave | Application | Source |
|------|-------------|--------|
| 0 | `openeverest-crds` | OpenEverest CRD chart |
| 1 | `openeverest` | OpenEverest Helm chart |
| 2 | `provider-percona-server-mongodb` | Provider Helm chart |
| 3 | `databases` | Your Git repository with `Instance` manifests |

Sync waves order the Applications only inside a parent Application, so wrap the four in an [app of apps](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/). The parent also needs the `Application` health check from Step 1 to wait for each wave.

## Before you begin

- A cluster that meets the [prerequisites](prerequisites.md).
- Argo CD 3.3 or later. Older versions don't run the chart's [uninstall check](#uninstall).
- The OCI registry `ghcr.io/openeverest/charts`, registered in Argo CD as a Helm repository. It serves the OpenEverest chart, the CRD chart and the provider charts:

    ```yaml
    apiVersion: v1
    kind: Secret
    metadata:
      name: openeverest-charts
      namespace: argocd
      labels:
        argocd.argoproj.io/secret-type: repository
    stringData:
      name: openeverest
      type: helm
      url: ghcr.io/openeverest/charts
      enableOCI: "true"
    ```

- A cluster without OpenEverest 1.x: the chart refuses to install where it runs. To move OpenEverest 1.x to 2, see [Upgrade from OpenEverest v1](../upgrade/from_v1/upgrade_from_v1.md).

## Step 1: Add a health check for instances

Argo CD doesn't know how to read the health of an OpenEverest `Instance`. Without a health check, an Application reports **Healthy** even when an instance failed validation. Argo CD also [doesn't assess the health of an `Application`](https://argo-cd.readthedocs.io/en/stable/operator-manual/health/#argocd-app) by default, so an app of apps creates all its Applications at once instead of waiting for each wave. Merge these two checks into your existing `argocd-cm` ConfigMap, and keep its `app.kubernetes.io/part-of: argocd` label: Argo CD doesn't find the ConfigMap without it.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
  labels:
    app.kubernetes.io/part-of: argocd
data:
  resource.customizations.health.argoproj.io_Application: |
    hs = { status = "Progressing", message = "" }
    if obj.status ~= nil and obj.status.health ~= nil then
      hs.status = obj.status.health.status
      if obj.status.health.message ~= nil then
        hs.message = obj.status.health.message
      end
    end
    return hs
  resource.customizations.health.core.openeverest.io_Instance: |
    hs = { status = "Progressing", message = "Waiting for the provider to report on this Instance" }
    if obj.status == nil then
      return hs
    end
    if obj.metadata.generation ~= nil and obj.status.observedGeneration ~= nil
        and obj.status.observedGeneration < obj.metadata.generation then
      return hs
    end
    local ready = nil
    if obj.status.conditions ~= nil then
      for _, c in ipairs(obj.status.conditions) do
        if c.type == "Stalled" and c.status == "True" then
          hs.status = "Degraded"
          hs.message = c.message
          return hs
        end
        if c.type == "Ready" then
          ready = c
        end
      end
    end
    if ready ~= nil then
      hs.message = ready.message
      if ready.status == "True" then
        hs.status = "Healthy"
      end
    end
    return hs
```

With the `Instance` check, an instance that is stalled (for example, one that failed validation) shows as **Degraded** with the reason. An instance that is being created or updated shows as **Progressing**. An instance that is ready shows as **Healthy**. If the provider's admission webhook rejects a manifest, the sync itself fails with the reason.

## Step 2: Install OpenEverest

OpenEverest takes two Applications: one for its custom resource definitions (CRDs), from the `openeverest-crds` chart, and one for the core, which leaves the CRDs to the first. Use the same version for both.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: openeverest-crds
  namespace: argocd
  annotations:
    argocd.argoproj.io/sync-wave: "0"
spec:
  project: default
  source:
    repoURL: ghcr.io/openeverest/charts
    chart: openeverest-crds
    targetRevision: 2.0.0
  destination:
    server: https://kubernetes.default.svc
    namespace: openeverest-system
  syncPolicy:
    automated:
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
      - FailOnSharedResource=true
---
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: openeverest
  namespace: argocd
  annotations:
    argocd.argoproj.io/sync-wave: "1"
spec:
  project: default
  source:
    repoURL: ghcr.io/openeverest/charts
    chart: openeverest
    targetRevision: 2.0.0
    helm:
      skipCrds: true
  destination:
    server: https://kubernetes.default.svc
    namespace: openeverest-system
  ignoreDifferences:
    - group: ""
      kind: Secret
      name: openeverest-controller-webhook-tls
      namespace: openeverest-system
      jsonPointers: [/data]
    - group: admissionregistration.k8s.io
      kind: ValidatingWebhookConfiguration
      name: openeverest-controller-webhook
      jqPathExpressions: [".webhooks[]?.clientConfig.caBundle"]
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - RespectIgnoreDifferences=true
      - ServerSideApply=true
      - FailOnSharedResource=true
```

Why these settings are needed:

- **Two Applications, and `skipCrds: true`**. Helm installs the CRDs from the core chart only on the first install and never upgrades them. The `openeverest-crds` Application manages them instead, and `skipCrds` keeps the core Application from managing them too. Sync the CRDs first, on every upgrade: the core refuses to start on CRDs older than it needs.
- **No `prune` on the CRDs Application**. Argo CD ignores the `helm.sh/resource-policy: keep` annotation the CRDs carry. A CRD that Argo CD prunes, or deletes with the Application, takes every object of its kind with it, every instance and backup included.
- **The upgrade check**. The `openeverest-crds` chart checks, before anything is applied, that the new release can upgrade the one the cluster runs. Argo CD renders the chart without the cluster, so the chart runs the check again in a Job, `openeverest-crds-upgrade-check`, which Argo CD runs as a `PreSync` hook. It passes on a fresh install. When it refuses an upgrade, its log says why. It needs no setting.
- **`FailOnSharedResource=true`**. Install OpenEverest once per cluster. Its CRDs and cluster-scoped objects have fixed names, and Argo CD would otherwise take them over from another install with only a warning.
- **The webhook certificate and `caBundle`**. Unless you set `controller.webhook.certs`, the chart generates the controller's webhook certificate, and the CA that signs it, every time Argo CD renders it. Ignore the `openeverest-controller-webhook-tls` Secret and the webhooks' `caBundle` together: ignoring only one leaves a CA that didn't sign the served certificate, and the webhooks then reject every request.
- **`RespectIgnoreDifferences=true`**. Makes Argo CD skip the ignored fields when it applies, not only when it compares.

The chart renders no JWT key and no accounts: the server creates the `openeverest-jwt` and `openeverest-accounts` Secrets when it first starts, so they are not part of the Application and need no ignore rules. The server stores only hashes of passwords. It also creates the `openeverest-initial-admin-password` Secret with a random password, unless you set `server.initialAdminPassword`. Then the chart renders that Secret on every sync, and after you change the admin password Argo CD would bring it back with a password that no longer works: set the value only for the first sync, or leave it unset.

Get the initial admin password as described in [Install OpenEverest](install_everest_helm_charts.md#log-in).

## Step 3: Add a provider

Install the provider in a later sync wave. Add a `retry` policy: the provider's resources depend on OpenEverest CRDs that the Kubernetes API may not serve yet, and by default Argo CD stops after five retries.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: provider-percona-server-mongodb
  namespace: argocd
  annotations:
    argocd.argoproj.io/sync-wave: "2"
spec:
  project: default
  source:
    repoURL: ghcr.io/openeverest/charts
    chart: provider-percona-server-mongodb
    targetRevision: <provider-version>
  destination:
    server: https://kubernetes.default.svc
    namespace: openeverest-system
  ignoreDifferences:
    - group: ""
      kind: Secret
      name: provider-percona-server-mongodb-admission-cert
      namespace: openeverest-system
      jsonPointers: [/data]
    - group: admissionregistration.k8s.io
      kind: ValidatingWebhookConfiguration
      name: provider-percona-server-mongodb.openeverest.io
      jqPathExpressions: [".webhooks[]?.clientConfig.caBundle"]
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    retry:
      limit: 10
      backoff:
        duration: 10s
        factor: 2
        maxDuration: 3m
    syncOptions:
      - RespectIgnoreDifferences=true
      - ServerSideApply=true
```

Like the core chart, the provider chart generates its webhook certificate and CA every time Argo CD renders it, so ignore both here too. Otherwise a sync can replace the CA before the provider serves the new certificate, and until it does, Kubernetes admits instances without the provider's validation. You don't need the ignore rules if you set `admission.certs` or `admission.certManager.enabled`.

Replace `<provider-version>` with the newest provider release that works with your OpenEverest version: see [Extension compatibility](../extend/compatibility.md#find-the-release-that-works) for how to find it.

## Step 4: Manage instances in Git

Store `Instance` manifests in your repository and point an Application at them:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: databases
  namespace: argocd
  annotations:
    argocd.argoproj.io/sync-wave: "3"
spec:
  project: default
  source:
    repoURL: https://github.com/<your-org>/<your-repo>.git
    targetRevision: main
    path: databases
  destination:
    server: https://kubernetes.default.svc
    namespace: databases
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    retry:
      limit: 10
      backoff:
        duration: 10s
        factor: 2
        maxDuration: 3m
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
```

For example, `databases/mongodb.yaml`:

```yaml
apiVersion: core.openeverest.io/v1
kind: Instance
metadata:
  name: mongodb
  namespace: databases
spec:
  providerRef:
    name: percona-server-mongodb
  components:
    engine:
      type: mongod
      replicas: 3
      resources:
        requests:
          cpu: 500m
          memory: 1G
        limits:
          cpu: "1"
          memory: 2G
      storage:
        size: 10Gi
```

With `selfHeal`, Git is the source of truth. If someone scales the instance in the UI or with `kubectl`, Argo CD reverts the change. Make changes in Git.

:::warning[Removing a manifest deletes the database]

With `prune: true`, Argo CD deletes an instance, and by default its data, when its manifest disappears from Git. To prevent that, leave `prune` out, or add the `argocd.argoproj.io/sync-options: Prune=false` annotation to the `Instance`.

:::

## Day-2 operations

- **RBAC and SSO.** The chart renders the `openeverest-rbac` ConfigMap only when you set `server.rbac.enabled` or `server.rbac.policy`, and the `openeverest-settings` ConfigMap only when you set `server.oidc`. Set them, and Argo CD owns those ConfigMaps: it reverts changes made with `kubectl edit`, the `openeverest` CLI or the UI, and `openeverest settings oidc configure` refuses to change them (its `--print-values` flag prints the values to set instead). Leave them unset, and OpenEverest creates the ConfigMaps itself, outside the Application, so you can change them in the cluster. The rendered ConfigMaps carry `argocd.argoproj.io/sync-options: Prune=false`, so removing the values later leaves them in place. See [RBAC](../administer/rbac.md) and [SSO](../security/sso_idp_integration.md).
- **Passwords.** `openeverest accounts set-password` needs no ignore rules: the accounts are not part of the Application.
- **Upgrades.** Change `targetRevision` of both OpenEverest Applications to the same version in Git; the sync waves sync the CRDs first. Upgrade providers to versions that support the new OpenEverest version. See [Upgrade with Helm](../upgrade/upgrade_with_helm.md).

## Uninstall

:::warning

Deleting the `databases` Application this way deletes your instances and, by default, their data. Back up anything you want to keep first.

:::

Delete the Applications in reverse order, and wait for each one to be gone before you delete the next. The provider and OpenEverest have to be running to clean up the instances: without them, an `Instance` stays stuck on its finalizer.

1. If you use an app of apps, delete the parent without its children, so it doesn't bring them back:

    ```sh
    argocd app delete <parent-app> --cascade=false
    ```

2. Delete the instances, the provider and OpenEverest:

    ```sh
    argocd app delete databases --wait
    argocd app delete provider-percona-server-mongodb --wait
    argocd app delete openeverest --wait
    ```

    `kubectl delete application` removes only the Application and leaves its resources running, unless the Application has the `resources-finalizer.argocd.argoproj.io` finalizer.

    Deleting `openeverest` runs a `PreDelete` hook that refuses while OpenEverest still protects objects in use: monitoring destinations, backup storages and the Secrets they use. The Application then reports a `DeletionError`, and the log of the `openeverest-controller-uninstall-check` Job lists the objects. Delete them, or their namespaces, and the deletion continues.

3. Delete the CRDs, which also deletes every object of their kinds in the cluster, and the namespace with the ConfigMaps and Secrets OpenEverest created itself:

    ```sh
    argocd app delete openeverest-crds --wait
    kubectl delete ns openeverest-system
    ```

    The CRDs of the provider's Operator can stay behind. See [Remove CRDs](../uninstall/uninstall_everest_helm.md#remove-crds).
