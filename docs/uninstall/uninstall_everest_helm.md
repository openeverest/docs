# Uninstall OpenEverest

OpenEverest, its providers and its plugins are Helm releases, so you remove them with `helm uninstall`.

:::warning

Uninstalling OpenEverest removes all instances and their data from the Kubernetes cluster. Back up anything you want to keep first. Backups already written to S3-compatible storage stay in the bucket unless you delete them.

:::

## Before you begin

Delete your instances from the OpenEverest UI first. This lets the providers clean up the underlying resources while they are still running. Removing the Helm releases or namespaces first can leave orphaned resources behind.

## Uninstall OpenEverest

To uninstall OpenEverest, follow these steps:

1. List the Helm releases in the OpenEverest namespace to identify the OpenEverest core release and any installed providers. A fresh installation runs in `openeverest-system`. An installation upgraded from OpenEverest 1.x, and one of 2.0.0 Alpha 2 or an earlier pre-release, runs in `everest-system`: use that namespace, and the release names it lists, in the commands below.

    ```sh
    helm list -n openeverest-system
    ```

    <details>
    <summary>Expected output</summary>

    ```sh
    NAME                              NAMESPACE           REVISION  STATUS    CHART
    openeverest                       openeverest-system  1         deployed  openeverest-<version>
    openeverest-crds                  openeverest-system  1         deployed  openeverest-crds-<version>
    provider-percona-server-mongodb   openeverest-system  1         deployed  provider-percona-server-mongodb-<version>
    ```

    </details>

    The core release is the one of chart `openeverest`. `openeverest-crds` is listed only if you installed or upgraded the CRDs with their own chart.

2. Uninstall each provider, monitoring extension and plugin release. Repeat this command for every release listed in the previous step except the core and `openeverest-crds`:

    ```sh
    helm uninstall provider-percona-server-mongodb -n openeverest-system
    ```

3. Uninstall the OpenEverest core release, and the `openeverest-crds` release if there is one:

    ```sh
    helm uninstall openeverest -n openeverest-system
    helm uninstall openeverest-crds -n openeverest-system
    ```

    `helm uninstall openeverest` is refused while OpenEverest still protects objects in use: monitoring destinations, backup storages and Secrets that carry a finalizer only the OpenEverest controller removes. Without the controller, they and their namespaces couldn't be deleted. The log of the check lists the objects it found:

    ```sh
    kubectl logs -n openeverest-system job/openeverest-controller-uninstall-check
    ```

    Delete those objects, or the namespaces that hold them, while OpenEverest is still running, then uninstall again. To uninstall anyway, run `helm uninstall --no-hooks` and remove the finalizers from the objects left behind by hand.

4. Delete the OpenEverest namespace:

    ```sh
    kubectl delete ns openeverest-system
    ```

5. Remove the OpenEverest [Custom Resource Definitions (CRDs)](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/).

    :::warning[warning]

    Helm does not delete CRDs when you uninstall a release, `openeverest-crds` included, so this step is required for a complete removal. Deleting a CRD also deletes every custom resource of that type across the cluster. Make sure the CRDs are not used by anything outside OpenEverest before you delete them.

    :::

## Remove CRDs

All OpenEverest CRDs belong to API groups that end in `openeverest.io`. List them:

```sh
kubectl get crd -o name | grep 'openeverest\.io$'
```

Then delete them:

```sh
kubectl get crd -o name | grep 'openeverest\.io$' | xargs kubectl delete
```

:::warning[Provider CRDs]

Each provider brings the CRDs of the Operator it drives (for example, the Percona Server for MongoDB CRDs). These are cluster-scoped and are **not** removed when you uninstall the provider chart. Remove them only if no other workloads in the cluster depend on them. Inspect the remaining CRDs with:

```sh
kubectl get crd
```

:::
