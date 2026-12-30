# OpenEverest: Troubleshooting and diagnostics

This page is your go-to resource for tackling common issues and finding solutions. 

For limitations, see the [known limitations](../reference/known_limitations.md) section.

## General troubleshooting guidelines

Before troubleshooting, it's important to understand how OpenEverest works at a high level. Understanding how it works can help narrow down potential areas to investigate. You can refer to the [Kubernetes concepts guide](https://kubernetes.io/docs/concepts/)
 for background. This context will help you interpret Everest’s behavior when debugging.

- Refer to the [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/) for commonly used commands to inspect and troubleshoot Kubernetes resources when working with OpenEverest.

- Use logs and events for debugging.

### Key logs and commands

You can review different logs for additional information depending on the specific issue.

1. **Everest Core Components**

    | Logs                   | Command                                                                |
    | ---------------------- | ---------------------------------------------------------------------- |
    | OpenEverest controller | `kubectl logs -f deploy/openeverest-controller -n openeverest-system` |
    | OpenEverest server     | `kubectl logs -f deploy/openeverest-server -n openeverest-system`     |

    The commands on this page use `openeverest-system`, the namespace of a fresh installation. An installation upgraded from OpenEverest 1.x runs in `everest-system`: use that namespace instead.

2. **Providers (database operators)**

    Providers are installed as Helm releases in the OpenEverest namespace, and each provider bundles a database operator. List the installed providers and their operator deployments, then follow the operator logs:

    ```sh
    helm list -n openeverest-system
    kubectl get deploy -n openeverest-system
    kubectl logs -f deploy/<database-operator-deployment> -n openeverest-system
    ```

3. **Monitoring**

    OpenEverest installs no monitoring stack. Check the state of the monitoring resources, then the logs of the monitoring extension that serves the class:

    ```sh
    kubectl get monitoringclasses
    kubectl get monitoringdestinations,monitoringbindings -n <namespace>
    kubectl logs -f deploy/<monitoring-extension-deployment> -n openeverest-system
    ```

    See [Monitoring](../use/monitoring.md#troubleshoot-monitoring).

4. **Database and Proxy Pods**

    ```sh
    kubectl logs -f <pod-name of database or proxy> -c <database-container>
    ```

5. **Kubernetes Events**

    :::info[Important]

    Kubernetes keeps Events for one hour by default. Older events are lost.

    :::

    ```sh
    kubectl get events -n <namespace> --sort-by=".lastTimestamp"
    ```

    OpenEverest also records lifecycle events — who created, changed or deleted an object, and every change of an instance's status — as Kubernetes Events. See [Lifecycle events](../administer/events.md).

## Troubleshooting key areas

### Installation issues

For troubleshooting OpenEverest installation issues with the **Helm chart**, the following steps may be helpful:

1. **Permissions and privileges**

    Installing OpenEverest and its providers may require appropriate privileges.

     - OpenEverest installation may require `cluster-admin` privileges to create:
        - **CustomResourceDefinitions (CRDs)**
        - **Cluster-scoped resources** such as `Provider` objects

    If you encounter failures during installation, ensure your user account has the appropriate permissions. 

    :::note

    Application teams frequently encounter problems when installing operators due to **insufficient privileges**.

    :::

    Run the following command to check if the required privileges are granted:

    ```sh
    kubectl auth can-i <verb> <resource> --namespace <namespace>
    ```

    To verify if you can create CRDs, run the following command:

    ```
    kubectl auth can-i create crd
    ```

    Ensure that your cluster administrator grants the required privileges before you **retry** the installation.

2. **Helm Chart validation**

    - Verify the installation status of the Helm chart. A properly functioning chart should be in a **Deployed** status. 

        To verify the values used during the chart installation, run the following command:

        ```sh
        helm list -n openeverest-system
        NAME           NAMESPACE             REVISION    UPDATED                                 STATUS      CHART                     APP VERSION
        openeverest    openeverest-system    1           2026-12-30 16:24:56.577713 +0000 UTC    deployed    openeverest-2.0.0-rc.1    2.0.0-rc.1
        ```

    - The OpenEverest installation has many components, so it will fail if any **subcomponent installations fail**. Check the relevant namespace where components are installed, along with the logs and events.

3. **Resource availability**

    If the cluster has no available resources to run pods, the Helm installation will wait for the specified `--timeout` (5 minutes by default) before failing.
    
    In such cases, check if any pod is stuck in the **Pending** state due to insufficient resources:

    ```sh
    kubectl get pods -A --field-selector=status.phase=Pending
    ```

    :::note

    This behavior is not confined to jobs alone. If the cluster lacks sufficient resources, any component may remain in a **Pending** state.

    :::

4. **Local kind setup initialization timing**

    When using local Kubernetes environments such as `kind`, Helm installation may initially time out while cluster components are still stabilizing. This behavior may be more noticeable in local environments such as WSL2.

    Example:

    ```sh
    Error: INSTALLATION FAILED: failed post-install:
    timed out waiting for the condition
    ```

    During startup, `openeverest-server` may temporarily restart if Kubernetes API connectivity is not yet available. This does not always indicate an installation failure.

    Before retrying the installation, verify whether OpenEverest components are still progressing:

    ```sh
    kubectl get pods -n openeverest-system
    ```

    Review logs if required:

    ```sh
    kubectl logs -f deploy/openeverest-server -n openeverest-system
    ```

    :::note

    Temporary pod restarts during local kind setup may occur while Kubernetes components initialize. Allow the cluster to stabilize before reinstalling OpenEverest.

    :::

For detailed information on the installation process, see [Installation overview](installation_overview.md)

### UI, API and authorization issues

To troubleshoot issues with the OpenEverest UI, API, or authorization, check the `openeverest-server` deployment.

1. **Check `openeverest-server` Pod health**

    If the OpenEverest API is not working, check the status of the `openeverest-server` pod, specifically its **Status** and **Restarts**.

    ```sh
    kubectl get po -l app.kubernetes.io/name=openeverest,app.kubernetes.io/component=server -n openeverest-system

    NAME                                READY STATUS  RESTARTS AGE
    openeverest-server-78699679d4-kgqk5 1/1   Running  0       4d23h
    ```

2. **Check `openeverest-server` logs**

    ```sh
    kubectl logs -f deploy/openeverest-server -n openeverest-system
    ```

3. **Check authorization**

    If a user sees a `401`, fix authentication first. If the user sees a `403`:

    1. Check the server's view of the identity with `GET /v1/whoami`.
    2. Check `namespaces, read` if the expected namespace is absent.
    3. Check the exact operation with `POST /v1/self-access-reviews`.
    4. For a form body, retry the write with `dryRun=Authorization`.
    5. Read every `cause.field` and `cause.required` grant in the `403`.
    6. Confirm that a policy change produced a different `OpenEverest-Authz-Revision`.

    A denied action may be hidden in the UI. A failed permission review is different: it is unknown, not denied, and can be retried. The API still checks the request if the user submits it.

    Inspect the active [RBAC](../administer/rbac.md) policy:

    ```sh
    kubectl get configmap openeverest-rbac -n openeverest-system -o yaml
    ```

    Keep the ConfigMap private when collecting diagnostics: it contains your policy and group assignments. Send the relevant `whoami`, self-access review, or 403 response with tokens and unrelated user data removed. See [Diagnose access](../administer/rbac.md#diagnose-access) for the commands and response meanings.

4. **Local access via Port Forwarding**

    If you experience any access issues or lag in the OpenEverest UI or API, try port-forwarding to the service and check the latency compared to accessing it via a **LoadBalancer** or **NodePort**. 

    ```sh
    kubectl port-forward svc/openeverest-server 8080:8080 -n openeverest-system
    ```
    Once you have set up the port-forward, access the webpage using [http://localhost:8080](http://localhost:8080).

### Database operation issues

Here are the common issues related to the database operations:

1. **Check the `openeverest-controller` logs**

    Check the `openeverest-controller` logs if the `Instance` object has not been created or if there are any issues.

    ```sh
    kubectl logs -f deploy/openeverest-controller -n openeverest-system
    ```

2. **Check the `Instance` object**

    The `STATUS` column names what the instance is doing or what is wrong, and `-o wide` adds the message. `kubectl describe` lists every condition: the checks that are `False` or `Unknown` tell you where to look. See [Instance status](../crd/instance.md#status).

    ```sh
    kubectl get instance <instance-name> -n <namespace> -o wide
    kubectl describe instance <instance-name> -n <namespace>
    kubectl get instance <instance-name> -n <namespace> -o yaml
    ```

    If the instance has the `Unattended` condition, no provider is working on it: the provider isn't installed, or it isn't running. Check the provider's deployment and logs.

3. **Check the provider's underlying database object**

    From the `Instance`, the provider creates the database operator's own custom resource (for example, a `PerconaServerMongoDB`). Inspect it and the provider's operator logs:

    ```sh
    kubectl get <db-cr> <name> -n <namespace>
    kubectl describe <db-cr> <name> -n <namespace>
    kubectl logs -f deploy/<database-operator-deployment> -n openeverest-system
    ```

4. **Check the database pod logs**

    ```sh
    kubectl logs -f <database-pod-name> -c <database-container-name>
    ```
