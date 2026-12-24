# Backup and restore

PVC data is backed up with [Kopiur](https://github.com/home-operations/kopiur),
a Kopia operator.

## Repository

`gitops/apps/kopiur/deploy/repository.yaml` defines one `ClusterRepository`,
`local-nfs`, usable from every namespace. It is a Kopia filesystem repository
on the external HDD, mounted over NFS from `192.168.18.10:/mnt/nfs/kopiur`. The
directory and its export are created by `setup_nfs_server.yaml`.

The repository is encrypted with `KOPIA_PASSWORD` from
`kopiur-system/kopiur-repository-secret`, which is synced from Proton Pass.
Without that password the backups cannot be read, so keep the Proton Pass item
safe.

## What is backed up

Each app has a `backup.yaml` holding a `SnapshotPolicy` and a
`SnapshotSchedule`: a daily snapshot at 01:00 Europe/Dublin, one daily snapshot
retained, and a quick verification at 02:00.

| Namespace        | PVC                    |
| ---------------- | ---------------------- |
| `dispatcharr`    | `dispatcharr-conf`     |
| `gatus-system`   | `gatus-gatus-sidecar`  |
| `homeassistant`  | `homeassistant-data`   |
| `media-system`   | `jellyfin-conf`        |
| `media-system`   | `maintainerr-conf`     |
| `media-system`   | `nzbget-conf`          |
| `media-system`   | `prowlarr-conf`        |
| `media-system`   | `radarr-conf`          |
| `media-system`   | `seerr-conf`           |
| `media-system`   | `sonarr-conf`          |
| `ntfy-system`    | `ntfy-ntfy-data`       |
| `sound-system`   | `music-assistant-data` |

Not backed up:

- `media-storage`, the media library itself.
- The CloudNativePG clusters (`dispatcharr-pg`, `pocket-id-pg`) and the Pocket
  ID data volume.
- The Beszel hub and agent volumes.
- Anything outside the cluster. The repository sits on a single disk in the
  same house as the data it protects.

## Restore

Each backed-up app has a `restore/restore.yaml` holding a `Restore` that
overwrites the PVC from the latest snapshot. These files are deliberately left
out of the app's `kustomization.yaml`, so Flux never applies them.

1. Stop the app by setting `replicas: 0` in Git, and wait for Flux to apply it.
   Scaling with `kubectl` alone does not last, because Flux scales it back.
2. Apply the restore:

   ```bash
   kubectl apply -f gitops/apps/media-system/sonarr/restore/restore.yaml
   kubectl get restore -n media-system sonarr-restore -w
   ```

3. When it completes, delete the `Restore` and set `replicas` back in Git:

   ```bash
   kubectl delete -f gitops/apps/media-system/sonarr/restore/restore.yaml
   ```

To restore an older snapshot, change `spec.source.fromPolicy.offset`: `0` is
the latest. With `keepDaily: 1` there is normally only one to choose from.

## Add a backup for a new PVC

Copy `backup.yaml` and `restore/restore.yaml` from an existing app, change the
names and the PVC, add `backup.yaml` to the app's `kustomization.yaml`, and
make the app's Flux `Kustomization` depend on `kopiur-deploy`.
