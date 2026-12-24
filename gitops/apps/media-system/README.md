# Media system

## Web UIs

LAN addresses are defined by the services in this directory:

| App          | URL                          |
| ------------ | ---------------------------- |
| Jellyfin     | `http://192.168.18.221:8096` |
| Maintainerr  | `http://192.168.18.225:6246` |
| NZBGet       | `http://192.168.18.229:6789` |
| Prowlarr     | `http://192.168.18.222:9696` |
| Radarr       | `http://192.168.18.223:7878` |
| Seerr        | `http://192.168.18.220:5055` |
| Sonarr       | `http://192.168.18.224:8989` |

Jellyfin and Seerr are also exposed on the tailnet. Dispatcharr runs in its own
namespace, at `http://192.168.18.227`.

Each app keeps its config on a `<app>-conf` PVC on `nfs-internal-ssd`, backed
up daily (see [Backup and restore](../../../docs/008-backup-restore.md)). Jellyfin,
NZBGet, Radarr and Sonarr share the `media-storage` PVC, mounted at `/data`.

## NZBGet notifications

The pod installs `ntfy.py` to `/config/scripts` at startup. In NZBGet, enable it
under **Settings > Extension Scripts** and set:

- `NTFY_URL`: `http://ntfy.ntfy-system.svc.cluster.local`
- `NTFY_TOPIC`: `homelab`