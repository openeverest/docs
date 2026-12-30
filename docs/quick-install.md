import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Quickstart

This guide creates a local Kubernetes cluster, installs OpenEverest and a provider, and creates your first instance. It takes about fifteen minutes.

:::warning[Release candidate]

OpenEverest 2.0.0-rc.1 is a release candidate and is not intended for production. Install it on a fresh cluster: it can't upgrade an earlier 2.0 preview in place, and the chart refuses to install in a cluster that runs OpenEverest 1.x. To move an OpenEverest 1.x installation to 2, see [Upgrade from OpenEverest v1](upgrade/from_v1/upgrade_from_v1.md).

:::

## Before you start

You need:

- [Docker](https://docs.docker.com/get-docker/) with at least 8 GB of memory available, and [k3d](https://k3d.io/#installation) 5 or later. To use a cluster you already have instead, see [Prerequisites](install/prerequisites.md).
- [`kubectl`](https://kubernetes.io/docs/tasks/tools/).
- [Helm](https://helm.sh/docs/intro/install/) 3.

## 1. Create a cluster

<Tabs>
<TabItem value="k3d" label="Local cluster (k3d)">

Create a cluster with three nodes, so that instances with three members can spread across them:

```sh
k3d cluster create openeverest \
  --agents 2 \
  --image rancher/k3s:v1.37.1-k3s1
```

k3d points `kubectl` at the new cluster. Check that the nodes are ready:

```sh
kubectl get nodes
```

```text
NAME                       STATUS   ROLES           AGE   VERSION
k3d-openeverest-agent-0    Ready    <none>          10s   v1.37.1+k3s1
k3d-openeverest-agent-1    Ready    <none>          9s    v1.37.1+k3s1
k3d-openeverest-server-0   Ready    control-plane   13s   v1.37.1+k3s1
```

</TabItem>
<TabItem value="existing" label="Existing cluster">

Any cluster with Kubernetes 1.32 or later and a default StorageClass works, in any cloud or on-premises. See [Prerequisites](install/prerequisites.md) for what it needs.

Check that `kubectl` points at it:

```sh
kubectl get nodes
```

</TabItem>
</Tabs>

## 2. Install OpenEverest

Install the core from the OpenEverest chart registry into the `openeverest-system` namespace:

```sh
helm install openeverest oci://ghcr.io/openeverest/charts/openeverest \
  --version 2.0.0-rc.1 \
  --namespace openeverest-system \
  --create-namespace
```

`--version` installs OpenEverest 2.0.0-rc.1. Always pass it, so that you get the release this guide describes.

Wait until the pods are running:

```sh
kubectl get pods -n openeverest-system
```

```text
NAME                                      READY   STATUS    RESTARTS   AGE
openeverest-controller-6d9c7b8f5d-4xk2p   1/1     Running   0          40s
openeverest-controller-6d9c7b8f5d-r7q9m   1/1     Running   0          40s
openeverest-plugin-hub-566d44f99-k7554    1/1     Running   0          40s
openeverest-server-7b6db64b79-728z8       1/1     Running   0          40s
```

The controller runs two replicas by default, so that its admission webhooks keep answering while one restarts.

## 3. Add a provider

The core does not run any technology by itself. Install at least one [provider](extend/providers.md) into the same namespace. This guide uses the PostgreSQL provider:

```sh
helm install provider-percona-postgresql \
  oci://ghcr.io/openeverest/charts/provider-percona-postgresql \
  --version 0.10.0 \
  --namespace openeverest-system
```

The provider chart also installs the Kubernetes Operator it drives. Check that the provider is registered:

```sh
kubectl get providers
```

```text
NAME                 AGE
percona-postgresql   90s
```

The Helm release and the chart are named `provider-percona-postgresql`; the `Provider` it registers, which instances name in `spec.providerRef.name`, is `percona-postgresql`.

:::note[Provider versions]

Providers are released separately from OpenEverest, and each provider release is built for a specific OpenEverest version. Version 0.10.0 of the PostgreSQL provider is built for OpenEverest 2.0.0-rc.1. Without `--version`, Helm installs the newest provider release. If it needs a newer OpenEverest than the one installed, the install fails and names the OpenEverest it needs — see [Match the provider and core versions](install/install_providers.md#install-a-provider) and [Extension compatibility](extend/compatibility.md).

:::

To use other technologies, find their providers in the **Plugin Hub** inside OpenEverest. See [Add providers](install/install_providers.md).

## 4. Log in

1. Get the password of the `admin` user:

    ```sh
    kubectl get secret openeverest-initial-admin-password -n openeverest-system \
      -o jsonpath='{.data.password}' | base64 --decode
    ```

    The server generates this password when it first starts. To choose it yourself, add `--set server.initialAdminPassword=<password>` to the `helm install` command in step 2. Either way, [change it](administer/manage_users.md) after you log in: changing it deletes this Secret.

2. Forward the OpenEverest service to your machine:

    ```sh
    kubectl port-forward svc/openeverest-server 8080:8080 -n openeverest-system
    ```

3. Open [http://localhost:8080](http://localhost:8080) and log in as `admin`.

To expose OpenEverest permanently with a load balancer or an Ingress, see [Install OpenEverest](install/install_everest_helm_charts.md#expose-openeverest).

## 5. Create your first instance

Instances live in namespaces of your choice. Create one for this guide:

```sh
kubectl create namespace demo
```

1. On the **Instances** page, click the provider you installed.

    ![The Instances page lists the installed providers](images/v2-empty-state.png)

2. Select the `demo` namespace and enter a display name. The summary on the right shows the defaults the provider will use.

    ![Create an instance with the provider defaults](images/v2-create-quick.png)

3. Click **Create**.

The instance appears in the list with the status **Creating** and becomes **Ready** when all its components are running — on a local cluster, after two to three minutes. You can follow the same progress with `kubectl`:

```sh
kubectl get instances -n demo
```

```text
NAME        PROVIDER             VERSION   AVAILABLE   STATUS   AGE
orders-db   percona-postgresql   18.4-1    True        Ready    2m44s
```

## Clean up

To remove everything, delete the cluster:

```sh
k3d cluster delete openeverest
```

On an existing cluster, see [Uninstall](uninstall/uninstall_everest_helm.md).

## Next steps

- [Connect to the instance](how-tos/general/connect-to-instance.md).
- [Set up backup storage and schedule backups](backups_and_restore/AboutBackups.md).
- [Add users and configure access control](administer/rbac.md).

<span className="oe-button">[Create an instance with custom options →](how-tos/general/create-instance.md)</span>
