# Secrets

No secret values are committed to this repository. Secrets live in the
`homelab` vault in Proton Pass and are copied into the cluster by a small sync
job.

## Proton Pass sync

`gitops/apps/protonpass` runs a Deployment built from `images/protonpass`
(`pass-cli`, `kubectl` and `jq`). Every `sync-interval` (10 minutes) it:

1. Logs in to Proton Pass using the `protonpass-credentials` secret.
2. Lists the items in the `homelab` vault.
3. For each mapping in `secrets.json`, reads the item's password and applies a
   Kubernetes `Secret` in the target namespace.

`protonpass-credentials` is the one secret that has to be created by hand, in
the `protonpass` namespace.

## Mappings

Mappings live in `gitops/apps/protonpass/configmap.yaml`:

| Proton Pass item              | Secret                                            | Key              |
| ----------------------------- | ------------------------------------------------- | ---------------- |
| `GITHUB_TOKEN`                | `renovate/renovate-token`                         | `token`          |
| `CLOUDFLARED_TUNNEL_TOKEN`    | `cloudflared/cloudflared-credentials`             | `token`          |
| `CLOUDFLARE_DNS_TOKEN`        | `cert-manager/cloudflare-dns-token`               | `token`          |
| `HEADLAMP_CLIENT_SECRET`      | `flux-system/headlamp-client`                     | `secret`         |
| `OPENVPN_USER`                | `dispatcharr/openvpn-user`                        | `OPENVPN_USER`   |
| `OPENVPN_PASSWORD`            | `dispatcharr/openvpn-password`                    | `OPENVPN_PASSWORD` |
| `TAILSCALE_AUTH_KEY`          | `tailscale/tailscale-auth`                        | `TS_AUTHKEY`     |
| `KOPIUR_REPOSITORY_SECRET`    | `kopiur-system/kopiur-repository-secret`          | `KOPIA_PASSWORD` |
| `POCKET_ID_ENCRYPTION_KEY`    | `pocket-id-system/pocket-id-encryption-key`       | `ENCRYPTION_KEY` |
| `POCKET_ID_DATABASE_PASSWORD` | `pocket-id-system/pocket-id-database-credentials` | PostgreSQL       |
| `BESZEL_CLIENT_SECRET`        | `beszel/beszel-oidc`                              | `client-secret`  |
| `FLUX_CLIENT_SECRET`          | `flux-system/flux-web-oidc`                       | `client-secret`  |
| `GATUS_CLIENT_SECRET`         | `gatus-system/gatus-oidc`                         | `client-secret`  |
| `TINYAUTH_CLIENT_SECRET`      | `tinyauth/tinyauth-oidc`                          | `client-secret`  |

A mapping with a `postgresql` block produces a `kubernetes.io/basic-auth`
secret holding `username`, `password` and a ready-made `DB_CONNECTION_STRING`.

## Add a secret

1. Create a login item in the `homelab` vault. Its title must be unique in the
   vault and the value goes in the password field.
2. Add a mapping to `secrets.json`. The target namespace must already exist.
   The sync job's `ClusterRole` (`gitops/apps/protonpass/roles.yaml`) lets it
   write secrets in any namespace, so no extra RBAC is needed.

Reloader restarts the sync pod when the ConfigMap changes. Check the result
with:

```bash
kubectl logs -n protonpass deploy/protonpass
```

## Secrets created by hand

| Secret                   | Namespace     | Notes                                               |
| ------------------------ | ------------- | --------------------------------------------------- |
| `protonpass-credentials` | `protonpass`  | Proton Pass login for the sync job                  |
| `basic-access-auth`      | `flux-system` | Git credentials for Flux, see [GitOps](./006-gitops.md) |
| `beszel-agent-auth`      | `beszel`      | See the [Beszel notes](../gitops/apps/beszel/README.md) |

## Other pieces

- The External Secrets operator is installed (`gitops/apps/external-secrets`)
  but no `SecretStore` or `ExternalSecret` is defined yet.
- `headlamp-client` is injected into the Headlamp `HelmRelease` through Flux
  `postBuild.substituteFrom` (`gitops/cluster/headlamp.yaml`).
- CloudNativePG generates the application credentials for its own clusters,
  for example `dispatcharr-pg-app`.
