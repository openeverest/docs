# Users

OpenEverest has two kinds of users:

- **Built-in users**, stored in the `openeverest-accounts` Secret in the namespace OpenEverest runs in: `openeverest-system`, or `everest-system` for an installation upgraded from OpenEverest 1.x. The server creates the `admin` user when it first starts.
- **Single sign-on users** from an OpenID Connect identity provider. They are managed in the identity provider, not in OpenEverest. See [Single sign-on](../security/sso_idp_integration.md).

What a user can do is decided by [role-based access control](rbac.md). Built-in users and SSO users are treated the same way.

:::note

This page is about the users who log in to OpenEverest. To manage the users *inside* your databases, use the connection credentials of each instance (see [Connect to an instance](../how-tos/general/connect-to-instance.md)) or look for a user-management plugin in the [Plugin Hub](../extend/hub.md).

:::

## Manage built-in users with the openeverest CLI

`openeverest accounts` manages built-in users directly through your kubeconfig. It stores passwords as salted PBKDF2-SHA256 hashes.

Download the `openeverest` binary for your platform, such as `openeverest-linux-amd64`, from the [v2.0.0-rc.1 release](https://github.com/openeverest/openeverest/releases/tag/v2.0.0-rc.1). The commands find OpenEverest in `openeverest-system`; for an installation upgraded from OpenEverest 1.x, add `--openeverest-namespace everest-system` or set `OPENEVEREST_NAMESPACE`. `everestctl` is the CLI of OpenEverest 1.x only.

| Task | Command |
| --- | --- |
| Show the initial `admin` password | `openeverest accounts initial-admin-password` |
| List users | `openeverest accounts list` |
| Create a user | `openeverest accounts create --username alice --password "$PASSWORD"` |
| Change a password | `openeverest accounts set-password --username alice --new-password "$PASSWORD"` |
| Delete a user | `openeverest accounts delete --username alice` |
| Sign out all users | `openeverest accounts reset-jwt-keys` |

Omit `--password` or `--new-password` to be prompted for it instead.

New users can log in but have no permissions until you grant them a role. See [RBAC](rbac.md).

## The initial admin password

The initial `admin` password is the chart value `server.initialAdminPassword` or, when that is unset, a random one the server generates. It is kept in plain text in the `openeverest-initial-admin-password` Secret, under the key `password`:

```sh
kubectl get secret openeverest-initial-admin-password -n openeverest-system \
  -o jsonpath='{.data.password}' | base64 -d
```

Changing the `admin` password, for example with `openeverest accounts set-password --username admin`, deletes that Secret, after which `openeverest accounts initial-admin-password` fails. To stop using the `admin` user altogether, switch to [single sign-on](../security/sso_idp_integration.md) and disable it.

## How built-in users are stored

The `users.yaml` key of the `openeverest-accounts` Secret holds one entry per user:

```yaml
admin:
  enabled: true
  capabilities:
    - login
  passwordHash: <hash>
  passwordMtime: "2026-11-04T09:30:00Z"
```

- `enabled: false` blocks the user from logging in.
- `capabilities` lists what the account can be used for. `login` allows logging in to the UI and getting API tokens.
- `passwordHash` is a PHC string, `$pbkdf2-sha256$i=600000$<salt>$<hash>`. Write passwords with `openeverest accounts` rather than editing the Secret: the server reads this field as a hash, never as a password.
- Changing a password updates `passwordMtime`, which invalidates the user's existing sessions.

## Sessions

Logging in issues a short-lived access token and a refresh token. See [Sessions and tokens](../security/session_management.md).
