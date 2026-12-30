# TLS

OpenEverest can use Transport Layer Security (TLS) for all incoming connections to its UI and API. TLS ensures that communication between clients and the API server is encrypted, protecting data from interception or tampering. Administrators can configure server certificates and private keys to enable **secure HTTPS access**, enhancing the overall security posture for production environments.

:::note

- When TLS is enabled, the `openeverest-server` service listens on port 443 and accepts only `https` traffic; `http` traffic is rejected. To use another port, set `server.service.port`.
- We do not support redirects from `http` to `https`.
- Self-signed certificates aren't trusted by most browsers, so it's best to use a trusted certificate from a Certificate Authority (CA) in production.

:::

The server reads its certificate (`tls.crt`) and key (`tls.key`) from the Secret named by `server.tls.secret.name`, `openeverest-server-tls` by default. The chart never takes a certificate or a key in its values and never renders that Secret. It comes from one of three sources, described below: cert-manager, a Secret you create, or a self-signed certificate the server creates when the Secret is missing. The server picks up a renewed certificate without a restart.

## TLS setup with OpenEverest

:::info[Important]

The examples below use Helm. To enable TLS on an existing installation, use the same values with `helm upgrade openeverest oci://ghcr.io/openeverest/charts/openeverest --version 2.0.0-rc.1 --namespace openeverest-system --reset-then-reuse-values`.

:::

### The Plugin Hub and TLS

With TLS enabled, the server serves HTTPS on its in-cluster name (`openeverest-server.<namespace>.svc`), for which no public CA issues certificates. The [Plugin Hub](../extend/hub.md) trusts only publicly trusted CAs, so it can't verify the server's self-signed or private-CA certificate, and the chart refuses to install until you choose one of these:

- point the Plugin Hub at a URL of the server with a publicly trusted certificate, such as your Ingress host name: `--set plugin-hub.openeverest.url=https://<your-ingress-host>`;
- or leave the Plugin Hub out: `--set plugins.hub.enabled=false`.

The examples below set `plugin-hub.openeverest.url`. Replace `openeverest.example.com` with your host name.

### Use Cert-manager (recommended)     

#### Prerequisites

- Ensure that [cert-manager](https://cert-manager.io/docs/) has been deployed on your Kubernetes cluster.

- Ensure that you have a properly configured **Issuer** or **ClusterIssuer** in place. See the [documentation](https://cert-manager.io/docs/configuration/) for details.

#### Set up OpenEverest using cert-manager

Here are the steps to set up the OpenEverest server using cert-manager:

1. Create a configuration file named `values.yaml`:

    ```yaml
    server:
      tls:
        enabled: true
        certificate:
          create: true
          domain: openeverest.example.com
          issuer:
            group: cert-manager.io
            kind: ClusterIssuer
            name: your-cluster-issuer
    plugin-hub:
      openeverest:
        url: https://openeverest.example.com
    ```

    Replace **openeverest.example.com** with your actual domain name. The chart renders a cert-manager `Certificate` that writes the `openeverest-server-tls` Secret, and the server waits for it.

2. Install OpenEverest using the above values:

    ```sh
    helm install openeverest oci://ghcr.io/openeverest/charts/openeverest --version 2.0.0-rc.1 --create-namespace \
    -n openeverest-system \
    -f values.yaml
    ```

<details>
<summary>Alternative methods for configuring TLS in OpenEverest</summary>

### Use self-signed certificates

When TLS is enabled and the `openeverest-server-tls` Secret is missing, the server creates it at startup, with a self-signed certificate for its service's names. It is meant for trying OpenEverest out, not for production:

```sh
helm install openeverest oci://ghcr.io/openeverest/charts/openeverest --version 2.0.0-rc.1 --create-namespace \
-n openeverest-system \
--set server.tls.enabled=true \
--set plugins.hub.enabled=false
```

This example leaves the Plugin Hub out, because it can't verify a self-signed certificate. To serve your own certificate later, replace the Secret's content.

### Configure TLS with custom certificates

Here are the steps to set up the OpenEverest server using custom certificates:

1. Prepare your certificate (`tls.crt`) and private key (`tls.key`) files.

2. Create the Secret, before you install or at any time later:

    ```sh
    kubectl create namespace openeverest-system
    kubectl create secret tls openeverest-server-tls \
      --namespace openeverest-system \
      --cert=tls.crt \
      --key=tls.key
    ```

    You can also create it with External Secrets, Sealed Secrets or SOPS, so that the key stays out of Helm's release records. To use another name, set `server.tls.secret.name` to it.

3. Install OpenEverest with TLS enabled:

    ```sh
    helm install openeverest oci://ghcr.io/openeverest/charts/openeverest --version 2.0.0-rc.1 \
    -n openeverest-system \
    --set server.tls.enabled=true \
    --set plugin-hub.openeverest.url=https://openeverest.example.com
    ```

</details>

An installation upgraded from OpenEverest v1 with `openeverest-v1-to-v2` keeps v1's Secret, `everest-server-tls` (or the one v1's `server.tls.secret.name` named), and its certificate.
