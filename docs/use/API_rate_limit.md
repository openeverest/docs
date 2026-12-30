# API rate limiting

OpenEverest limits the number of requests its API accepts, to protect the server from overload and to slow down password guessing.

| Limit | Default | How to change |
| --- | --- | --- |
| API requests per second, for each server replica | 100 | Helm value `server.apiRequestsRateLimit` |
| Login requests (password grant) per second, per client IP address | 5 | Environment variable `LOGIN_RATE_LIMIT` |
| SSO token exchanges per second, per client IP address | 10 | Environment variable `SSO_TOKEN_EXCHANGE_RATE_LIMIT` |

When a limit is reached, the API responds with `429 Too Many Requests`. Repeated failed logins from the same IP address are slowed down further, with increasing delays. SSO token exchanges have their own limit, so SSO users renewing their sessions in many browser tabs don't use up the password login limit.

## Change the limits

Large installations with many instances and users may need a higher API limit. Set it with Helm:

```sh
helm upgrade openeverest oci://ghcr.io/openeverest/charts/openeverest \
  --version 2.0.0-rc.1 \
  --namespace openeverest-system \
  --reset-then-reuse-values \
  --set server.apiRequestsRateLimit=200
```

To change the login limit, add an environment variable to the server in your Helm values:

```yaml
server:
  env:
    - name: LOGIN_RATE_LIMIT
      value: "3"
```

The server restarts to apply the change. If you use `kubectl port-forward`, start it again afterwards.
