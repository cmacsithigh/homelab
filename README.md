# homelab

Code for the majority of my home lab: a small K3s cluster on Raspberry Pis,
provisioned with Ansible and managed with Flux.

## Hardware

| Inventory host | Kubernetes node | Address         | Role                                                              |
| -------------- | --------------- | --------------- | ----------------------------------------------------------------- |
| `server`       | `pi4-server`    | `192.168.18.10` | K3s server, NFS server for the external HDD and the Kopia backups |
| `rpi5-worker`  | `rpi5-worker`   | `192.168.18.14` | K3s agent, NFS server for the internal SSD, MetalLB announcer     |
| `rc2`          | none            | `192.168.18.11` | Hallway speaker (Snapcast client)                                 |
| `rc0`          | none            | `192.168.18.13` | Bedroom speaker (Snapcast client)                                 |

## Repository layout

| Path                  | Purpose                                                                    |
| --------------------- | -------------------------------------------------------------------------- |
| `ansible/`            | Host provisioning: SSH keys, K3s, NFS, speakers, package updates           |
| `gitops/cluster/`     | One Flux `Kustomization` per app. This is the path Flux syncs              |
| `gitops/apps/`        | The manifests each Flux `Kustomization` points at                          |
| `gitops/automations/` | Flux image repositories, policies and update automations                   |
| `images/`             | Custom images (`mpd`, `mympd`, `snapserver`, `protonpass`) pushed to GHCR  |
| `docs/`               | Setup guides and runbooks                                                  |

## What runs here

| Area          | Components                                                                                   |
| ------------- | -------------------------------------------------------------------------------------------- |
| GitOps        | Flux Operator and `FluxInstance`, image automation, Renovate (in-cluster CronJob)            |
| Networking    | MetalLB (L2), cloudflared tunnel, Traefik, Tailscale operator, cert-manager (DNS-01)         |
| Identity      | Pocket ID (OIDC), Tinyauth in front of apps without OIDC support                             |
| Secrets       | Proton Pass sync (custom), External Secrets operator                                         |
| Storage       | Two NFS subdir provisioners, CloudNativePG, Kopiur (Kopia) backups                           |
| Observability | Gatus with gatus-sidecar, Beszel, ntfy, Flux alerts to ntfy, Headlamp                        |
| Maintenance   | system-upgrade-controller, descheduler, Eraser, Reloader                                     |
| Apps          | Home Assistant, Jellyfin, Sonarr, Radarr, Prowlarr, NZBGet, Seerr, Maintainerr, Dispatcharr  |
| Audio         | Music Assistant, MPD, Snapserver, Snapcast clients on the speakers                           |

## Documentation

Setup, in order:

1. [Manual setup](./docs/001-manual-init.md)
2. [Set up the K3s cluster](./docs/002-setup-k3s.md)
3. [Set up a speaker](./docs/003-setup-speaker.md)
4. [Mount the external hard drive](./docs/004-mount-extrnal-hdd.md)

Operations:

- [Migrate a PostgreSQL cluster to SSD storage](./docs/005-migrate-postgres-storage.md)
- [GitOps with Flux](./docs/006-gitops.md)
- [Secrets](./docs/007-secrets.md)
- [Backup and restore](./docs/008-backup-restore.md)
- [Networking and access](./docs/009-networking.md)

App notes live beside the manifests:
[Beszel](./gitops/apps/beszel/README.md),
[Home Assistant](./gitops/apps/homeassistant/README.md),
[Media system](./gitops/apps/media-system/README.md).
