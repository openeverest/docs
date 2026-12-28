import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Install OpenEverest using Helm

This section explains how to install OpenEverest using [Helm](https://helm.sh/) as an alternative to `everestctl`. Helm charts simplify the deployment process by packaging all necessary resources and configurations, making them ideal for automating and managing installations in Kubernetes environments.

OpenEverest Helm charts can be found in [openeverest/helm-charts](https://github.com/openeverest/helm-charts/tree/v1.x/charts/everest) repository in Github.

:::info[Important]

If you installed OpenEverest using Helm, make sure to uninstall it exclusively through Helm for a seamless removal.

:::

## Install OpenEverest and deploy database namespaces

Here are the steps to install OpenEverest and deploy additional database namespaces:

1. Add the OpenEverest Helm repository:

    ```sh
    helm repo add openeverest https://openeverest.github.io/helm-charts/
    helm repo update
    ```

2. Install OpenEverest:

    ```sh
    helm install everest openeverest/openeverest \
    --version "~1.18.0" \
    --namespace everest-system \
    --create-namespace
    ```

    <details>
    <summary>What's happening under the hood</summary>

    The command does the following:

    1. Deploys the OpenEverest components in the `everest-system` namespace. Currently, specifying a different namespace for OpenEverest is not supported.

    2. Deploys a new namespace called `everest` for your databases and the database operators.

        You can override the name of the database namespace by using the `dbNamespace.namespaceOverride` parameter. If you prefer to deploy just the core components, set `dbNamespace.enabled=false`

    </details>

    **Optional installation flags**

    | **Flags**          | **Description**                                                                                      |**Helm flag**                       |
|------------------|--------------------------------------------------------------------------------------------------|----------------------------------|
| PMM deployment | Deploy Percona Monitoring and Management (PMM) as a sub-chart. PMM will be automatically deployed within the `everest-system` namespace. | `--set pmm.enabled=true` |
| TLS enabled      | Enable TLS encryption for secure communication between OpenEverest components.| `--set server.tls.enabled=true`  |

    <details>
    <summary>Examples</summary>

    Install with PMM enabled  

    ```sh
    helm install everest-core openeverest/openeverest --namespace=everest-system --create-namespace --set pmm.enabled=true --version "~1.18.0"
    ```

    Install OpenEverest with TLS enabled:

    ```
    helm install everest openeverest/openeverest \
    --version "~1.18.0" \
    --namespace everest-system \
    --create-namespace
    --set server.tls.enabled=true
    ```

    For comprehensive instructions on enabling TLS for OpenEverest, see the section [TLS setup with OpenEverest](../security/tls_setup.md#tls-setup-with-percona-everest).

    </details>

4. Once the installation is complete, retrieve the `admin` password. 

    ```sh
    kubectl get secret everest-accounts -n everest-system -o jsonpath='{.data.users\.yaml}' | base64 --decode  | yq '.admin.passwordHash'
    ```

    - The default username for logging into the OpenEverest UI is `admin`. You can set a different default admin password by using the `server.initialAdminPassword` parameter during installation.

    - The default `admin` password is stored in plain text. It is highly recommended to update the password using `everestctl` to ensure that the passwords are hashed. Instructions for installing `everestctl` can be found at everestctl installation guide.

        To access detailed information on user management, see the [manage users in OpenEverest](../administer/manage_users.md#update-the-password) section.

4. Access the OpenEverest UI/API using one of the following options for exposing it, as OpenEverest is not exposed with an external IP by default:

        
    <Tabs>
    <TabItem value="load-balancer" label="Load Balancer">

    Use the following commands to change the Everest service type to `LoadBalancer`:

    1. Run the following command:

        ```sh
        helm upgrade everest-core openeverest/openeverest \
        --version "~1.18.0" \
        --namespace everest-system \
        --reuse-values \
        --set server.service.type=LoadBalancer
        ```

    2. Retrieve the external IP address for the `everest` service. This is the address where you can then launch OpenEverest at the end of the installation procedure. In this example, the external IP address used is `http://34.175.201.246`.

        ```sh
        kubectl get svc/everest -n everest-system
        ```

        <details>
        <summary>Expected output</summary>

        ```
        NAME      TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)          AGE
        everest   LoadBalancer   10.43.172.194   34.175.201.246       8080:8080/TCP    10s
        ```

        </details>

        <details>
        <summary>When TLS is enabled</summary>

        ```sh
        NAME      TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)          AGE
        everest   LoadBalancer   10.43.172.194   34.175.201.246       443:8080/TCP    10s
        ```

        </details>

    </TabItem>
    <TabItem value="node-port" label="Node Port">

    A NodePort is a service that makes a specific port accessible on all nodes within the cluster. It enables external traffic to reach services running within the Kubernetes cluster by assigning a static port to each node's IP address.

    1. Run the following command to change the Everest service type to `NodePort`:

        ```sh
        helm upgrade everest-core openeverest/openeverest \
        --version "~1.18.0" \
        --namespace everest-system \
        --reuse-values \
        --set server.service.type=NodePort
        ```
        The following output displays the port assigned by Kubernetes to the everest service, which is `32349` in this case.

        ```sh
        kubectl get svc/everest -n everest-system
        NAME      TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
        everest   NodePort   10.43.139.191   <none>        8080:32349/TCP   28m
        ```

        <details>
        <summary>When TLS is enabled</summary>

        ```
        kubectl get svc/everest -n everest-system
        NAME      TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
        everest   NodePort   10.43.139.191   <none>        443:32349/TCP   28m
        ```

        </details>

    2. Retrieve the external IP addresses for the kubernetes cluster nodes.

        <details>
        <summary>Expected output</summary>

        ```sh
        kubectl get nodes -o wide
        NAME                   STATUS   ROLES    AGE   VERSION             
        INTERNAL-IPEXTERNAL-IP  OS-IMAGE                        KERNEL-VERSION   
        CONTAINER-RUNTIME
        gke-everest-test-default-pool-8bbed860-65gx   Ready    <none>   3m35s   
        v1.30.3-gke.1969001   10.204.15.199   34.175.155.135   Container- 
        Optimized OS from Google   6.1.100+         containerd://1.7.19
        gke-everest-test-default-pool-8bbed860-pqzb   Ready    <none>   3m35s   
        v1.30.3-gke.1969001   10.204.15.200   34.175.120.50    Container- 
        Optimized OS from Google   6.1.100+         containerd://1.7.19
        gke-everest-test-default-pool-8bbed860-s0hg   Ready    <none>   3m35s   
        v1.30.3-gke.1969001   10.204.15.201   34.175.201.246   Container- 
        Optimized OS from Google   6.1.100+         containerd://1.7.19
        ```

        </details>

    3. To launch the OpenEverest UI and create your first database cluster, go to the IP address/port found in step 1 and 3 (if TLS is enabled). In this example, the external IP address used is `http://34.175.155.135:32349`. Nevertheless, you have the option to use any node IP specified in the above steps.

    </TabItem>
    <TabItem value="port-forwarding" label="Port Forwarding">

    Run the following command to setup a port-forward to the OpenEverest server service:

    ```sh
    kubectl port-forward svc/everest 8080:8080 -n everest-system 
    ```

    To launch the OpenEverest UI and create your first database cluster, go to your localhost IP address `http://127.0.0.1:8080`.

    <details>
    <summary>When TLS is enabled</summary>

    ```sh
    kubectl port-forward svc/everest 8443:443 -n everest-system
    ```

    OpenEverest will be available at `https://127.0.0.1:8443`.

    </details>

    </TabItem>
    </Tabs>

5. Deploy additional database namespaces:

    Once OpenEverest is successfully running, you can create additional database namespaces using the `everest-db-namespace` Helm chart. 

    If you set `dbNamespaces.enabled=false` in **step 2**, you can deploy a database namespace with the following command:

    ```sh
    helm install everest \
    openeverest/everest-db-namespace \
    --version "~1.18.0" \
    --create-namespace \
    --namespace <DB namespace>
    ```

    :::note

    -  All database operators are installed in your database namespace by default. You can override this by specifying one or more of the following options: `[dbNamespace.pxc=false, dbNamespace.pg=false, dbNamespace.psmdb=false]`.
    - Installation without chart hooks (i.e, the use of `--no-hooks`) is currently not supported.

    :::

## Configure parameters

You can customize various parameters in the OpenEverest Helm charts for your deployment to meet your specific needs. Refer to the [Helm documentation](https://helm.sh/docs/chart_best_practices/values/) to discover how to configure these parameters.

A few parameters are listed in the following table. For a detailed list of the parameters, see the [README](https://github.com/openeverest/helm-charts/blob/v1.x/charts/everest/README.md#configuration).

**openeverest/openeverest chart**

|**Key**|**Type**|**Default**|**Description**|
|------|---------|-----------|---------------|
|`server.initialAdminPassword`|string|""|Initial password configured for admin user.<br /><br /> If it is not set, a random password is generated. It is recommended to reset the admin password after installation.|
|`server.oidc`|object|\{\}|OIDC configuration for Everest.<br /><br /> These settings are applied only during installation. To modify the settings after installation, you have to manually update the everest-settings `ConfigMap`.|

**openeverest/everest-db-namespace subchart**

|**Key**|**Type**|**Default**|**Description**|
|-------|--------|-----------|---------------
|`pxc`|bool|true| Installs the Percona XtraDB Cluster operator if set.|
|everest-db-namespace|`postgresql`|bool|true| Installs the Percona Postgresql Server operator if set.|
|`psmdb`|bool|true| Installs the Percona Server MongoDB operator if set.|

## Next steps

<span className="oe-button">[Provision a database →](../use/db_provision.md)</span>
