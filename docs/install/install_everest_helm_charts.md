import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Install OpenEverest

OpenEverest is installed with Helm in two parts:

1. **The core** — the `openeverest` chart, published to `oci://ghcr.io/openeverest/charts`. It installs the server (UI and API), the controller, the custom resource definitions and the Plugin Hub into the namespace you install it in, `openeverest-system` in this guide.
2. **One or more providers** — one chart per technology. See [Add providers](install_providers.md).

:::warning[Release candidate]

OpenEverest 2.0.0-rc.1 is a release candidate and is not intended for production. Install it on a fresh cluster: it can't upgrade an earlier 2.0 preview in place, and the chart refuses to install in a cluster that runs OpenEverest 1.x. To move an OpenEverest 1.x installation to 2, use `openeverest-v1-to-v2`: see [Upgrade from OpenEverest v1](../upgrade/from_v1/upgrade_from_v1.md). An installation it upgrades stays in the `everest-system` namespace and keeps the name of its v1 Helm release: use those in the commands below.

:::

Check the [prerequisites](prerequisites.md) first.

## Install the core

1. Install the chart from the OpenEverest chart registry. OCI charts need no `helm repo add`:

    ```sh
    helm install openeverest oci://ghcr.io/openeverest/charts/openeverest \
      --version 2.0.0-rc.1 \
      --namespace openeverest-system \
      --create-namespace
    ```

    Install OpenEverest once per cluster: its cluster-scoped objects have fixed names, so a second release in another namespace fails.

    Always pass `--version`, so that you install the release this guide describes. To list the available versions, add the OpenEverest Helm repository, which serves the same charts:

    ```sh
    helm repo add openeverest https://openeverest.io/openeverest
    helm search repo openeverest/openeverest --devel --versions
    ```

    If you already have a repository named `openeverest` for OpenEverest 1.x (`https://openeverest.github.io/helm-charts/`), `helm repo add` refuses the name: pick another one, such as `openeverest-v2`, and use it in the search. Don't run `helm repo add --force-update` on the existing one: your OpenEverest 1.x upgrades would then pull OpenEverest 2.

2. Check that the core is running:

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

3. [Add at least one provider](install_providers.md). Without providers, OpenEverest has no technology to deploy.

## Log in

OpenEverest creates an `admin` user when the server first starts. Unless you set a password with `server.initialAdminPassword`, it generates a random one and keeps it in the `openeverest-initial-admin-password` Secret:

```sh
kubectl get secret openeverest-initial-admin-password -n openeverest-system \
  -o jsonpath='{.data.password}' | base64 --decode
```

`openeverest accounts initial-admin-password` prints it too.

:::note

OpenEverest stores only hashes of passwords, in the `openeverest-accounts` Secret. The initial admin password is the exception: it stays in plain text in `openeverest-initial-admin-password` until you change it, for example with `openeverest accounts set-password --username admin`, which deletes that Secret. See [Users](../administer/manage_users.md).

:::

## Expose OpenEverest

The `openeverest-server` service has the type `ClusterIP` by default, so OpenEverest is not reachable from outside the cluster. Choose one of the options below.

<Tabs>
<TabItem value="port-forwarding" label="Port forwarding">

Good for testing. Forward the service to your machine:

```sh
kubectl port-forward svc/openeverest-server 8080:8080 -n openeverest-system
```

Open [http://localhost:8080](http://localhost:8080). With TLS enabled, the service listens on port 443 instead: forward it and open `https://localhost:8443`:

```sh
kubectl port-forward svc/openeverest-server 8443:443 -n openeverest-system
```

</TabItem>
<TabItem value="load-balancer" label="Load balancer">

Change the service type to `LoadBalancer`:

```sh
helm upgrade openeverest oci://ghcr.io/openeverest/charts/openeverest \
  --version 2.0.0-rc.1 \
  --namespace openeverest-system \
  --reset-then-reuse-values \
  --set server.service.type=LoadBalancer
```

Get the external address once the load balancer is provisioned:

```sh
kubectl get svc openeverest-server -n openeverest-system
```

```text
NAME                 TYPE           CLUSTER-IP      EXTERNAL-IP      PORT(S)          AGE
openeverest-server   LoadBalancer   10.43.172.194   34.175.201.246   8080:31925/TCP   10s
```

Open `http://<EXTERNAL-IP>:8080`. To select a load balancer implementation, set `server.service.loadBalancerClass`.

</TabItem>
<TabItem value="ingress" label="Ingress">

You need an Ingress controller in the cluster. Enable the Ingress in the chart and set your host name:

```yaml title="openeverest-values.yaml"
ingress:
  enabled: true
  ingressClassName: nginx
  hosts:
    - host: openeverest.example.com
      paths:
        - path: /
          pathType: ImplementationSpecific
  tls:
    - secretName: openeverest-ingress-tls
      hosts:
        - openeverest.example.com
```

```sh
helm upgrade openeverest oci://ghcr.io/openeverest/charts/openeverest \
  --version 2.0.0-rc.1 \
  --namespace openeverest-system \
  --reset-then-reuse-values \
  -f openeverest-values.yaml
```

Check that the Ingress has an address:

```sh
kubectl get ingress -n openeverest-system
```

</TabItem>
<TabItem value="node-port" label="NodePort">

Change the service type to `NodePort`:

```sh
helm upgrade openeverest oci://ghcr.io/openeverest/charts/openeverest \
  --version 2.0.0-rc.1 \
  --namespace openeverest-system \
  --reset-then-reuse-values \
  --set server.service.type=NodePort
```

Find the assigned port and the address of any node:

```sh
kubectl get svc openeverest-server -n openeverest-system
kubectl get nodes -o wide
```

Open `http://<node-address>:<node-port>`.

</TabItem>
</Tabs>

## Configure the installation

You can pass values with `--set` or with a values file (`-f values.yaml`). On `helm upgrade`, pass `--reset-then-reuse-values` (Helm 3.14 or later), as the commands on this page do, to keep the values you set before: without it, Helm resets every value you don't pass again. Don't use `--reuse-values`: it also keeps the previous chart's defaults, as if you had set them, over the new chart's. The most common values:

| Value | Default | Description |
| --- | --- | --- |
| `server.initialAdminPassword` | random | Password of the `admin` user created at installation. |
| `server.service.type` | `ClusterIP` | Type of the `openeverest-server` service: `ClusterIP`, `NodePort` or `LoadBalancer`. |
| `server.service.port` | `8080`, or `443` with TLS | Port of the `openeverest-server` service. |
| `server.tls.enabled` | `false` | Serve the UI and API over HTTPS. See [TLS](../security/tls_setup.md). |
| `server.oidc.issuerUrl`, `server.oidc.clientId` | — | Enable single sign-on at installation. See [Single sign-on](../security/sso_idp_integration.md). |
| `server.rbac.enabled`, `server.rbac.policy` | unset | Enable role-based access control. See [RBAC](../administer/rbac.md). |
| `server.apiRequestsRateLimit` | `100` | API requests allowed per second. See [API rate limiting](../use/API_rate_limit.md). |
| `ingress.*` | disabled | Ingress for the UI and API. |
| `plugins.hub.enabled` | `true` | Install the [Plugin Hub](../extend/hub.md). |
| `telemetry.enabled` | `true`; `false` in pre-release charts such as 2.0.0-rc.1 | Send anonymous usage data. See [Telemetry](../reference/telemetry.md). |
| `telemetry.url` | empty | Override the destination to which the server sends telemetry. |
| `telemetry.interval` | `24h` | Reporting interval. The minimum is `1h`. |
| `telemetry.dryRun` | `false` | Write the report to the server log instead of sending it. |

`server.initialAdminPassword` is read only when the server first starts, to create the `admin` user. `server.oidc` and `server.rbac` are different: when you set them, the chart renders the `openeverest-settings` and `openeverest-rbac` ConfigMaps from them on every install and upgrade, and puts them back over any change made in the cluster. When you leave them unset, OpenEverest creates these ConfigMaps itself and the chart leaves them alone, so you can change the settings as the linked pages describe. Manage each one either from values or in the cluster, not both.

To see every available value:

```sh
helm show values oci://ghcr.io/openeverest/charts/openeverest --version 2.0.0-rc.1
```

## Verify the chart

Every release signs the chart it pushes to `oci://ghcr.io/openeverest/charts` with [cosign](https://docs.sigstore.dev/cosign/system_config/installation/), keyless, from the OpenEverest release workflow. To check that a chart was built and pushed by that workflow:

```sh
cosign verify ghcr.io/openeverest/charts/openeverest:2.0.0-rc.1 \
  --certificate-identity-regexp '^https://github\.com/openeverest/openeverest/\.github/workflows/release\.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

The same command verifies the CRD chart, `ghcr.io/openeverest/charts/openeverest-crds`.

## Next steps

To manage OpenEverest with GitOps, see [Install with Argo CD](install_with_argocd.md).

<span className="oe-button">[Add providers →](install_providers.md)</span>  <span className="oe-button">[Create an instance →](../how-tos/general/create-instance.md)</span>
