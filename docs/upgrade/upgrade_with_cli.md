import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Upgrade OpenEverest using everestctl

:::warning[ACTION REQUIRED: OpenEverest and Bitnami Container Catalog changes]

Bitnami is **restructuring** its container catalog on **September 29, 2025**. To avoid potential failures in OpenEverest operations, follow the steps outlined in this [post](https://github.com/openeverest/openeverest/discussions/1663).

:::

:::tip[Upgrading to OpenEverest 2]

These steps upgrade OpenEverest within version 1. To upgrade a v1 installation to OpenEverest 2 in place, keeping your databases and their data, use the `everest-v1-to-v2` tool: see [Upgrade from OpenEverest v1](https://openeverest.io/docs/next/upgrade/from_v1/upgrade_from_v1/). OpenEverest 2 is a preview release, not yet meant for production.

:::

OpenEverest regularly releases updates that contain bug fixes, security improvements, and other enhancements to improve the overall performance of your database.

## Before you upgrade

### OpenEverest and everestctl version compatibility

- For most cases, we recommend installing the latest version of `everestctl` before attempting an upgrade.
- If you're working with older versions, you must use `everestctl` versions 1.2 and 1.3 for OpenEverest 1.2 and 1.3, respectively. However, starting with OpenEverest 1.4, use `everestctl` version 1.4 or higher.

### Upgrade constraints

You can **only upgrade one minor version** at a time. For instance, you can upgrade from version 1.4.0 to version 1.5.0 but you cannot directly upgrade from version 1.4.0 to version 1.6.0.  

## Upgrade instructions

<Tabs>
<TabItem value="version-170" label="Version 1.7.0">

### Upgrade to OpenEverest 1.7.0

Before you upgrade to OpenEverest 1.7.0, run the following command:

```sh
kubectl label namespaces everest-system app.kubernetes.io/managed-by-
```

:::note

This command removes the label `app.kubernetes.io/managed-by` from the `everest-system` namespace. This label was used in earlier versions of OpenEverest and may interfere with the working of `everestctl` during an upgrade.

:::

Depending on the version of OpenEverest originally installed, you may see different outputs:

<details>
<summary>OpenEverest initially installed versions 1.4.0 and onwards</summary>

You will get the following output:

```sh
label "app.kubernetes.io/managed-by" not found.
namespace/everest-system not labeled
```

</details>

<details>
<summary>OpenEverest initially installed versions prior to 1.4.0</summary>

You will get the following output:

```sh
namespace/everest-system unlabeled
```

</details>

To upgrade OpenEverest, run the following command:

```sh
everestctl upgrade
```

You can always check the available options by running:

```sh
everestctl upgrade --help
```

</TabItem>
<TabItem value="version-130-and-onwards" label="Version 1.3.0 and onwards">

### Upgrade to OpenEverest 1.3.0+

To upgrade OpenEverest, run the following command:

```sh
everestctl upgrade
```

<details>
<summary>Example: Upgrade from version 1.4.0 to 1.5.0</summary>

**Install OpenEverest version 1.4.0**

```sh
everestctl install --version 1.4.0 
❓ Provide database namespaces to be managed by Everest: everest 
❓ Which operators do you want to install?
[X] MySQL
[X] MongoDB
> [X] PostgreSQL
ℹ️  Installing Everest version 1.4.0

✅  Installing Everest Helm chart
✅  Ensuring Everest API deployment is ready
✅  Ensuring Everest operator deployment is ready
✅  Ensuring OLM components are ready
✅  Ensuring Everest CatalogSource is ready
✅  Ensuring monitoring stack is ready
✅  Provisioning database namespace 'everest'

🚀 Thank you for installing Everest (v1.4.0)!
```

**Now, upgrade to OpenEverest version 1.5.0**

```sh
everestctl upgrade                
ℹ️  Upgrading Everest to version 1.5.0

✅  Upgrading Custom Resource Definitions
✅  Upgrading Helm chart
✅  Ensuring Everest API deployment is ready
✅  Ensuring Everest operator deployment is ready
✅  Ensuring Everest CatalogSource is ready

🚀 Everest has been upgraded to version 1.5.0
```

</details>

</TabItem>
<TabItem value="version-120" label="Version 1.2.0">

### Upgrade to OpenEverest 1.2.0

To upgrade OpenEverest, run the following command:

```sh
everestctl upgrade
```

When upgrading to 1.2.0 using the CLI command `everestctl upgrade`, all your existing backup storages and monitoring instances will be automatically migrated to the namespaces specified in their `.spec.allowedNamespaces` fields.

Following the upgrade, your databases should not experience any downtime. Your backup, restore, and monitoring functionalities should continue to operate normally. 

In the unlikely event that your upgrade fails, and you need to manually migrate these resources, follow the steps in [how to resolve upgrade failures in OpenEverest 1.2.0](#how-to-address-a-failed-upgrade) section.

<details>
<summary>Resolving upgrade failures due to the breaking API changes</summary>

OpenEverest 1.2.0 includes some [breaking API changes](../api_rbac.md#navigating-the-breaking-api-changes-for-rbac). While all your resources will be migrated automatically, in the unlikely event that your upgrade fails and you need to manually migrate these resources, follow the steps below:

1. List the existing backup-storages:

    ```
    kubectl get backupstorages -n everest-system -oyaml > new-backupstorages.yaml
    ```

2. Check whether the backup storage has been retrieved.

    ```sh
    cat new-backupstorages.yaml

    apiVersion: everest.percona.com/v1alpha1
    kind: BackupStorage
    metadata:
    name: s3
    namespace: everest-system
    spec:
    allowedNamespaces:
    - my-cool-namespace
    - another-cool-namespace
    bucket: my-cool-bucket
    credentialsSecretName: s3
    description: s3
    endpointURL: https://s3.us-west-2.amazonaws.com
    forcePathStyle: false
    region: us-west-2
    type: s3
    verifyTLS: true
    ```

    :::note

    You may see more than one object, depending on the number of objects created.

    :::

3. Edit `new-backupstorages.yaml` as follows:

    1. For each `BackupStorage` retrieved, create a copy in each namespace specified under `.spec.allowedNamespaces`.

    2. Remove (or unset) `.spec.allowedNamespaces` in each copy of the `BackupStorages` object.

    3. Ensure that `.metadata` contains only `name` and `namespace`.

    <details>
    <summary>Example</summary>

    ```sh
    apiVersion: everest.percona.com/v1alpha1
    kind: BackupStorage
    metadata:
    name: s3
    namespace: my-cool-namespace
    spec:
    allowedNamespaces: []
    bucket: my-cool-bucket
    credentialsSecretName: s3
    description: s3
    endpointURL: https://s3.us-west-2.amazonaws.com
    forcePathStyle: false
    region: us-west-2
    type: s3
    verifyTLS: true
    ---
    apiVersion: everest.percona.com/v1alpha1
    kind: BackupStorage
    metadata:
    name: s3
    namespace: another-cool-namespace
    spec:
    allowedNamespaces: []
    bucket: my-cool-bucket
    credentialsSecretName: s3
    description: s3
    endpointURL: https://s3.us-west-2.amazonaws.com
    forcePathStyle: false
    region: us-west-2
    type: s3
    verifyTLS: true
    ```

    </details>

4. Create your new backup storages:

    ```
    kubectl apply -f new-backupstorages.yaml
    ```

    A similar set of steps can also be followed for monitoring configs as well:

    ```
    kubectl get monitoringconfigs -n everest-monitoring > new-monitoringconfigs.yaml   
    ```

</details>

</TabItem>
<TabItem value="versions-prior-to-120" label="Versions prior to 1.2.0">

### Upgrade to versions older than 1.2.0

:::note

It is recommended that you create backups of your databases prior to upgrading OpenEverest.

:::

During the upgrade of OpenEverest, only OpenEverest and Everest operator are upgraded, whereas the database operators, database clusters and backups remain unchanged.

1. If you are using `everestctl` v1.1.0 or newer to upgrade from a version prior to v1.0.0, you need to execute the following command:

    ```sh
    kubectl get deployments everest-operator-controller-manager -n everest-system -o jsonpath='{.spec.template.spec.containers[?(@.name=="manager")].env[?(@.name=="DB_NAMESPACES")].value}' | tr ',' '\n' | xargs -I {} kubectl label namespaces {} app.kubernetes.io/managed-by=everest
    ```

2. To upgrade OpenEverest, use the following command:

    ```sh
    everestctl upgrade
    ```

    <details>
    <summary>Expected output</summary>

    ```
    everestctl upgrade
    2024-05-03T12:06:47Z    info    upgrade/upgrade.go:156  Current Everest version is 0.9.1        {"component": "upgrade"}
    2024-05-03T12:06:47Z    info    upgrade/upgrade.go:164  Found available upgrade to Everest version 0.10.0   {"component": "upgrade"}
    2024-05-03T12:06:47Z    info    upgrade/upgrade.go:167  Checking requirements for upgrade to Everest 0.10.0 {"component": "upgrade"}
    2024-05-03T12:06:47Z    info    upgrade/upgrade.go:310  Checking cli version requirements       {"component": "upgrade"}
    2024-05-03T12:06:47Z    info    upgrade/upgrade.go:339  Checking operator requirements in namespace n1  {"component": "upgrade"}
    2024-05-03T12:06:47Z    info    upgrade/upgrade.go:121  Upgrading Percona Catalog to 0.10.0 {"component": "upgrade"}
    2024-05-03T12:06:47Z    info    upgrade/upgrade.go:130  Waiting for install plan for Everest operator   {"component": "upgrade"}
    2024-05-03T12:07:14Z    info    upgrade/upgrade.go:139  Upgrading Everest to 0.10.0 in namespace everest-system     {"component": "upgrade"}
    2024-05-03T12:07:26Z    info    upgrade/upgrade.go:400  Approving install plan install-nv76r for Everest operator       {"component": "upgrade"}
    2024-05-03T12:07:26Z    info    upgrade/upgrade.go:406  Waiting for install plan installation of Everest operator to finish     {"component": "upgrade"}
    2024-05-03T12:07:28Z    info    upgrade/upgrade.go:148  Everest has been upgraded to version 0.10.0 {"component": "upgrade"}
    ```

    </details>

</TabItem>
</Tabs>

## How to address a failed upgrade

If the upgrade fails, you can attempt it again. If the issue persists, [create a GitHub issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue#creating-an-issue-from-a-repository).

## After your upgrade is complete

After upgrading your OpenEverest version, follow the instructions in step 3 and step 4 of the [installation](../install/installEverest.md) section to reset the admin password and expose the `everest` service.
