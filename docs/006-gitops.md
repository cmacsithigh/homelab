# GitOps with Flux

Everything in the cluster is reconciled from this repository by Flux, installed
through the Flux Operator.

## Bootstrap

```bash
ansible-playbook ./ansible/playbooks/install_flux_operator.yaml
```

The playbook runs on the local machine. It installs the `flux-operator` Helm
chart with `ansible/data/flux-values.yaml`, then applies
`gitops/apps/base/flux-instance.yaml`. From then on Flux manages its own
operator and instance from `gitops/apps/base`.

Two secrets must exist before the cluster can reconcile itself. Neither is in
Git:

| Secret                   | Namespace     | Used by                                                   |
| ------------------------ | ------------- | --------------------------------------------------------- |
| `basic-access-auth`      | `flux-system` | `FluxInstance` pull secret for this repository (and push) |
| `protonpass-credentials` | `protonpass`  | Proton Pass sync, see [Secrets](./007-secrets.md)         |

Flux image automation pushes commits to `main`, so the token in
`basic-access-auth` needs write access to the repository.

## Layout

```
gitops/
  cluster/       one Flux Kustomization per app, synced from ./gitops/cluster
  apps/          the manifests each Kustomization points at
  automations/   ImageRepository, ImagePolicy and ImageUpdateAutomation objects
```

The `FluxInstance` syncs `./gitops/cluster` every minute. Each file there is a
Flux `Kustomization` that depends on `base` and points at a directory in
`gitops/apps`. Operators that ship CRDs are split in two so the custom
resources wait for the CRDs:

| Operator     | Install path               | Resources path               |
| ------------ | -------------------------- | ---------------------------- |
| cert-manager | `apps/cert-manager/base`   | `apps/cert-manager/deploy`   |
| Kopiur       | `apps/kopiur/base`         | `apps/kopiur/deploy`         |
| MetalLB      | `apps/metallb/base`        | `apps/metallb/deploy`        |

## Add an app

1. Create `gitops/apps/<app>/` with a `kustomization.yaml`, a `namespace.yaml`
   and the manifests.
2. Create `gitops/cluster/<app>.yaml`, copying an existing entry. Add
   `dependsOn` for anything it needs, for example `cloudnative-pg` for a
   database or `kopiur-deploy` for backups.
3. For a container image, add an `ImageRepository` and `ImagePolicy` to
   `gitops/automations/<app>.yaml`, list the file in
   `gitops/automations/kustomization.yaml`, and mark the image line:

   ```yaml
   image: ghcr.io/example/app:1.2.3 # {"$imagepolicy": "flux-system:<policy>"}
   ```

4. Give a `LoadBalancer` service a free address from the table in
   [Networking and access](./009-networking.md).
5. If the app keeps state on a PVC, add a `backup.yaml` and a
   `restore/restore.yaml`. See [Backup and restore](./008-backup-restore.md).
6. Check it builds before pushing:

   ```bash
   kustomize build gitops/apps/<app>
   ```

## Updates

Three mechanisms keep versions current:

| Mechanism                 | Covers                                               | How it lands                          |
| ------------------------- | ---------------------------------------------------- | ------------------------------------- |
| Flux image automation     | Images and OCI charts marked with `$imagepolicy`     | Commits straight to `main`            |
| Renovate                  | Everything else: Helm chart versions, Actions, bases | Pull requests, no automerge           |
| system-upgrade-controller | K3s itself                                           | In place, weekdays 02:00 to 04:00 UTC |

Renovate runs in the cluster as a CronJob at 02:00 Europe/Dublin
(`gitops/apps/renovate`) and discovers every `cmacsithigh/*` repository. Its
config is `gitops/apps/renovate/config.json`; the `renovate.json` at the
repository root only applies the recommended preset.

Flux image update commits are announced on the `homelab` ntfy topic
(`gitops/apps/notifications`).

## Custom images

`.github/workflows/build-push-images.yaml` builds `mpd`, `mympd`, `snapserver`
and `protonpass` from `images/` and pushes them to `ghcr.io/cmacsithigh`. It
runs on pushes to `main` that touch `images/**`, the workflow or
`.releaserc.json`. semantic-release picks the version from the conventional
commits, every image is tagged with that version and `latest`, and Flux image
automation then rolls the new tag out.

## Useful commands

```bash
flux get kustomizations
flux get helmreleases -A
flux get images all -A
flux reconcile kustomization <name> --with-source
flux logs --level=error
```

## Web UI

The Flux Operator serves a web UI on port `9080` of the `flux-operator` service,
at `https://flux.ciansheehy.co`. Users sign in with Pocket ID and their groups
map to roles in `gitops/apps/base/rbac.yaml`:

| Pocket ID group | Role              | Access                                                      |
| --------------- | ----------------- | ----------------------------------------------------------- |
| `admins`        | `flux-web-admin`  | Read everything, and reconcile, suspend, resume and restart |
| `regular`       | `flux-web-reader` | Read Flux resources and workloads, but not Secrets          |

The operator will not start with an empty client secret, so the `HelmRelease`
carries a placeholder that `flux-web-oidc` overrides once Proton Pass has synced
it. Until then sign-in fails but reconciliation works. The secret is picked up
on the next hourly reconcile, or straight away with:

```bash
flux reconcile helmrelease flux-operator -n flux-system
```
