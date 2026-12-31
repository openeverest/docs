# Role-based access control

Role-based access control (RBAC) decides what each user can see and do in OpenEverest — in the UI and in the API. It is based on [Casbin](https://casbin.org/) policies: you grant actions on resources to users, groups or roles, and you can scope each grant to a namespace or a single object.

RBAC is **disabled** by default: every user who can log in can do everything. Enable it before you give other people access.

## Enable RBAC

RBAC is configured in the `openeverest-rbac` ConfigMap in the namespace OpenEverest runs in, `openeverest-system` (`everest-system` for an installation upgraded from OpenEverest 1.x):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: openeverest-rbac
  namespace: openeverest-system
data:
  enabled: "true"
  policy.csv: |
    g, admin, role:admin
```

Edit it with:

```sh
kubectl edit configmap openeverest-rbac -n openeverest-system
```

OpenEverest watches the ConfigMap and applies changes within seconds, without a restart.

:::warning

If the new policy is invalid, OpenEverest rejects all of it and keeps enforcing the previous policy. It only logs `Invalid RBAC policy detected, keeping the previous policy` in the `openeverest-server` log. If RBAC was disabled before, it stays disabled, and every user can still do everything. If `openeverest-server` restarts while the policy is invalid, it does not start. [Validate a policy](#validate-a-policy) before you apply it.

:::

You can also manage the policy with the Helm values `server.rbac.enabled` and `server.rbac.policy`. When either is set, the chart renders the ConfigMap from them on every install and upgrade, so an upgrade puts back the values over any edit; when neither is set, the chart leaves the ConfigMap alone. Manage it from values or by editing it, not both.

:::warning

Keep at least one user in `role:admin`. If you lock yourself out, edit the ConfigMap with `kubectl`.

:::

## How RBAC affects the UI

The UI and the API enforce the same operation requirements. The UI does not parse `policy.csv`.

Before showing an action, the UI asks the API whether the current user may perform that operation:

- A denied action is hidden.
- A list can be available for all, some or none of the objects in its scope.
- A form can open with `conditional` access when the base operation is allowed but one or more fields need more permissions.
- A failed permission check is treated as unknown, not denied. The UI can show a notice and may leave the page usable while the request is retried.
- A `403` can name several missing grants. A cause that maps to a form field is shown at that field; other causes are shown on the request.

These checks improve the UI, but they are not the security boundary. The API authorizes every request again. A stale UI answer cannot grant access.

OpenEverest refreshes UI permission answers when its authorization revision changes. It also refreshes after a forbidden response and periodically while the tab is visible. A fresh permission check is made before a save that references a Secret.

`GET /v1/whoami` is a diagnostic endpoint. It shows the current subject, groups, roles and the number of effective rules. The UI must not use that identity data as a substitute for checking each operation.

For example, a user without `instances:create` sees the permission state instead of a provider action:

![A viewer without permission to create an instance](../images/rbac-viewer-denied.png)

A user with the operation permission sees the provider and can open its creation flow:

![An operator with permission to create an instance](../images/rbac-operator-create.png)

## Policy format

Each line of `policy.csv` is either a permission (`p`) or a role assignment (`g`):

```text
p, <subject>, <resource>, <action>, <object>
g, <user or group>, <role>
```

- **subject** — a user name, a group or a role. Built-in users are matched by user name. SSO users are matched by the `sub` claim of their token, and their groups by the `groups` claim. Role names start with `role:` by convention.
- **resource** — the type of object, see [Resources](#resources).
- **action** — see [Actions](#actions). `*` means all actions.
- **object** — which objects the permission applies to, see [Objects](#objects).

Wildcards (`*`) are allowed in the resource, the action and the object. A request is allowed if at least one policy allows it.

### Built-in role

`role:admin` has every action on every resource. Grant it with:

```text
g, admin, role:admin
```

### Resources

| Resource | Object format | What it controls |
| --- | --- | --- |
| `namespaces` | `<cluster>/<namespace>` | Which namespaces a user sees. |
| `providers` | `<cluster>/<provider>` | Installed providers. Users need `read` to create instances. |
| `instances` | `<cluster>/<namespace>/<instance>` | Instances. |
| `instance-presets` | `<cluster>/<namespace>/<preset>` | Namespaced instance presets. |
| `cluster-instance-presets` | `<cluster>/<preset>` | Cluster-wide instance presets. |
| `storage-classes` | `<cluster>/<class>` | Kubernetes storage classes (read-only). Users need `read` to choose a storage class for an instance. |
| `backup-storages` | `<cluster>/<namespace>/<storage>` | Backup storages. |
| `backup-storage-classes` | `<cluster>/<class>` | Object storage technologies a backup storage can use (read-only). Users need `read` on a class to create or update a backup storage of that class. |
| `backup-classes` | `<cluster>/<class>` | Backup classes. Users need `read` to configure backups. |
| `backups` | `<cluster>/<namespace>/<instance>` | Backups **of an instance** — the object is the instance, not the backup. |
| `restores` | `<cluster>/<namespace>/<instance>` | Restores **into an instance** — the object is the instance. |
| `backup-imports` | `<cluster>/<namespace>/<name>` | Scanning storages for backups to import. |
| `monitoring-destinations` | `<cluster>/<namespace>/<name>` | Monitoring destinations. Users need `read` on a destination to use it in an instance. |
| `monitoring-classes` | `<cluster>/<class>` | Monitoring technologies (read-only). |
| `monitoring-bindings` | `<cluster>/<namespace>/<name>` | Links between instances and destinations (read-only). |
| `secrets` | `<cluster>/<namespace>/<secret>` | Labelled Secrets, such as backup storage and monitoring credentials. `read` never returns their data. See [Secrets and credentials](../security/secrets.md). |
| `config-maps` | `<cluster>/<namespace>/<name>` | ConfigMaps managed by OpenEverest. |
| `plugins` | `<cluster>/<plugin>` | Plugins: `read` lists a plugin, so that the UI loads it, `use` opens its pages and calls its API, and `create` on every plugin of the cluster lets the user install extensions from the [Plugin Hub](../extend/hub.md). |
| `platform-events` | `*` | Login and logout [events](events.md) (`read` only). |
| `clusters` | `<cluster>` | Managed Kubernetes clusters. |

OpenEverest currently manages one Kubernetes cluster, which is always called `main`.

### Actions

| Action | Meaning |
| --- | --- |
| `read` | See the object. |
| `create`, `update`, `delete` | Change the object. |
| `read-connection` | Read an instance's credentials. **`read` does not include it**, so read-only users can see an instance without seeing its password. |
| `read-events` | Read the [lifecycle events](events.md) about an object. **`read` does not include it.** |
| `create-from-preset` | Create an instance only as an exact copy of an [instance preset](instance_presets.md). Users with `create` can create instances with any settings and don't need it. |
| `use` | Use a plugin's pages and API (on `plugins`), or reference a Secret from a backup storage or a monitoring destination (on `secrets`). |
| `*` | All actions. |

### Permission dependencies

A workflow can need more than one policy rule. The request checks the target object and the objects named by its body:

| Workflow | Common permissions |
| --- | --- |
| See a namespace | `read` on `namespaces`. |
| Create an Instance | `create` or `create-from-preset` on `instances`, plus `read` on the provider. |
| Name a storage class on an Instance | `read` on that `storage-classes` object. |
| Use a preset | `read` on the selected `instance-presets` or `cluster-instance-presets` object. |
| Use a monitoring destination | `read` on the destination. |
| Reference a Secret | `use` on the selected Secret. |
| Read database credentials | `read-connection` on the Instance. `read` alone is not enough. |
| Clone or restore from another Instance | The operation's own grant, plus `read-connection` on the source Instance. |
| Use a plugin | `read` and `use` on the plugin, for example `main/my-plugin`. |
| Install, upgrade or uninstall extensions from the Plugin Hub | `create` on `plugins` for every plugin of the cluster: `main/*` or `*/*`. A grant for some plugins only is not enough. To open the Plugin Hub, the user also needs `read` and `use` on `main/plugin-hub`. |

The server reports the missing grants it can identify from the request. It does not reveal whether an object exists when the caller is not allowed to see it.

### Objects

Objects are paths that start with the cluster name. Use `*` to match any value in a segment:

| Object | Matches |
| --- | --- |
| `*/*/*` | Every instance in every namespace. |
| `main/team-a/*` | Every instance in the `team-a` namespace. |
| `main/team-a/orders-db` | Only the `orders-db` instance. |
| `main/*` | Every namespace (for `namespaces`), every provider (for `providers`) or every plugin (for `plugins`). |

## Examples

### Read-only users

```text
p, role:viewer, namespaces, read, */*
p, role:viewer, providers, read, */*
p, role:viewer, backup-classes, read, */*
p, role:viewer, instances, read, */*/*
p, role:viewer, backups, read, */*/*
p, role:viewer, restores, read, */*/*
p, role:viewer, backup-storages, read, */*/*
g, alice, role:viewer
```

Alice can browse everything but can't change anything or see credentials.

### A team that owns a namespace

```text
p, role:team-a, namespaces, read, main/team-a
p, role:team-a, providers, read, */*
p, role:team-a, storage-classes, read, */*
p, role:team-a, backup-classes, read, */*
p, role:team-a, instances, *, main/team-a/*
p, role:team-a, backups, *, main/team-a/*
p, role:team-a, restores, *, main/team-a/*
p, role:team-a, backup-storages, *, main/team-a/*
p, role:team-a, backup-storage-classes, read, */*
p, role:team-a, secrets, *, main/team-a/*
p, role:team-a, monitoring-destinations, read, main/team-a/*
p, role:team-a, monitoring-classes, read, */*
g, bob, role:team-a
g, team-a-developers, role:team-a
```

Bob and every member of the `team-a-developers` group from the identity provider can manage instances, backups, restores, backup storages and their credentials in the `team-a` namespace, and see nothing else.

### Self-service with presets

```text
p, role:developer, namespaces, read, main/dev
p, role:developer, providers, read, */*
p, role:developer, instance-presets, read, main/dev/*
p, role:developer, cluster-instance-presets, read, */*
p, role:developer, instances, create-from-preset, main/dev/*
p, role:developer, instances, read, main/dev/*
p, role:developer, instances, read-connection, main/dev/*
p, role:developer, instances, delete, main/dev/*
```

Developers can create instances in `dev` only from presets, because they have `create-from-preset` but not `create`. An instance that differs from its preset — in any setting, label or annotation — is refused with `403` and reason `PresetMismatch`, and the message lists what differs.

### Access to a plugin

```text
p, role:team-a, plugins, read, main/my-plugin
p, role:team-a, plugins, use, main/my-plugin
```

Members of `role:team-a` see `my-plugin` in the UI and can use its pages and API. To grant every plugin, use `main/*`. The object always has two segments: `plugins, use, *` is invalid.

### Install extensions from the Plugin Hub

```text
p, role:hub-admin, plugins, create, main/*
p, role:hub-admin, plugins, read, main/*
p, role:hub-admin, plugins, use, main/plugin-hub
p, role:hub-admin, providers, read, */*
g, carol, role:hub-admin
```

Carol can open the Plugin Hub and install, upgrade and uninstall extensions with it. The Plugin Hub shows as installed only the providers and plugins that the user can read. Users who have `read` and `use` on `main/plugin-hub` but not `create` on `main/*` can browse the Plugin Hub, but not install anything.

## Validate a policy

Check a policy file for syntax errors, unknown roles, resources and actions before you apply it:

```sh
openeverest settings rbac validate --policy-file policy.csv
```

An invalid policy is never applied, so fix every error the validator reports. A warning that a line grants nothing, such as a line naming the removed `installed-extensions` resource, means that OpenEverest ignores that line. Without `--policy-file`, it checks the policy in the cluster. To get the `openeverest` CLI, see [Users](manage_users.md#manage-built-in-users-with-the-openeverest-cli).

## Diagnose access

### 1. Check the current identity

`GET /v1/whoami` shows the subject, groups, roles and the number of policy rules that apply:

```sh
curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:8080/v1/whoami | jq
```

If the identity is wrong, fix the user, token or IdP group mapping before changing the policy.

### 2. Check one operation

`POST /v1/self-access-reviews` checks what the current user may do without changing anything:

```sh
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  http://localhost:8080/v1/self-access-reviews \
  -d '{
    "items": [{
      "id": "create",
      "operation": "createInstance",
      "params": {"cluster": "main", "namespace": "dev"}
    }]
  }' | jq
```

Each item names an API operation and its parameters. A fully bound item returns a `decision`:

- `allowed` — the operation can be performed with the named parameters;
- `denied` — one or more requirements are missing;
- `conditional` — the base operation is allowed, but some fields need more permissions;
- `error` — the server could not answer the item.

An item that leaves out an object parameter asks about the whole scope. It returns `all`, `some` or `none`. Only `all` and `none` are guarantees; use a bound review to check one object.

### 3. Check a write body

Use `dryRun=Authorization` when the result depends on fields in the write body. For example, send the Instance body to the normal creation endpoint with the query parameter and no persistence:

```sh
curl -i -X POST -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  "http://localhost:8080/v1/clusters/main/namespaces/dev/instances?dryRun=Authorization" \
  --data @instance.json
```

Review a `403` response's `causes`. Each cause can contain a `field` and the `required` grants. Add every grant that the workflow needs; do not grant more broadly than necessary.

### 4. Check policy refresh

Every authenticated response can carry `OpenEverest-Authz-Revision`. Read the current value directly:

```sh
curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:8080/v1/authorization/revision | jq -r .revision
```

The value is opaque. Compare it only for equality. A changed value means clients should ask authorization questions again; it does not encode an order or timestamp.

## Use groups from your identity provider

See [RBAC with IdP groups](Idp_groups_integration.md).
