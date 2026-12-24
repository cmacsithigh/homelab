# Networking and access

## LAN addresses

MetalLB hands out `192.168.18.201` to `192.168.18.240` in L2 mode
(`gitops/apps/metallb/deploy/ip-ranges.yaml`), announced from `rpi5-worker`
only. The router's DHCP range must stop below `.201`, see
[Manual setup](./001-manual-init.md).

Every `LoadBalancer` service pins its address with the
`metallb.io/loadBalancerIPs` annotation:

| Address          | Service         | Port   |
| ---------------- | --------------- | ------ |
| `192.168.18.202` | Home Assistant  | `80`   |
| `192.168.18.203` | Headlamp        |        |
| `192.168.18.204` | Music Assistant | `8095` |
| `192.168.18.205` | Beszel Hub      | `8090` |
| `192.168.18.209` | Gatus           | `80`   |
| `192.168.18.211` | ntfy            |        |
| `192.168.18.220` | Seerr           | `5055` |
| `192.168.18.221` | Jellyfin        | `8096` |
| `192.168.18.222` | Prowlarr        | `9696` |
| `192.168.18.223` | Radarr          | `7878` |
| `192.168.18.224` | Sonarr          | `8989` |
| `192.168.18.225` | Maintainerr     | `6246` |
| `192.168.18.227` | Dispatcharr     | `80`   |
| `192.168.18.229` | NZBGet          | `6789` |
| `192.168.18.232` | Pocket ID       |        |

Update this table when adding a service. Free addresses: `.201`, `.206` to
`.208`, `.210`, `.212` to `.219`, `.226`, `.228`, `.230`, `.231` and `.233` to
`.240`.

Music Assistant and Snapserver use host networking on `pi4-server`, so the
Snapcast ports are reached on the node address, `192.168.18.10`.

## Public access

A cloudflared DaemonSet (`gitops/apps/cloudflared`) runs a Cloudflare Tunnel.
The public hostnames and their routes are configured in the Cloudflare
dashboard, not in this repository. Hostnames referenced here:

| Hostname                 | Service        |
| ------------------------ | -------------- |
| `home.ciansheehy.co`     | Home Assistant |
| `flux.ciansheehy.co`     | Flux web UI    |
| `status.ciansheehy.co`   | Gatus          |
| `headlamp.ciansheehy.co` | Headlamp       |
| `ntfy.ciansheehy.co`     | ntfy           |
| `pocketid.ciansheehy.co` | Pocket ID      |
| `auth.ciansheehy.co`     | Tinyauth, through Traefik |
| `maintainerr.ciansheehy.co` | Maintainerr, through Traefik |
| `music.ciansheehy.co`    | Music Assistant, through Traefik |
| `nzbget.ciansheehy.co`   | NZBGet, through Traefik |
| `prowlarr.ciansheehy.co` | Prowlarr, through Traefik |
| `radarr.ciansheehy.co` | Radarr, through Traefik |
| `sonarr.ciansheehy.co` | Sonarr, through Traefik |

## Tailnet access

The Tailscale operator (`gitops/apps/tailscale`) exposes a service to the
tailnet when the service sets `loadBalancerClass: tailscale`. Headlamp,
Jellyfin, Seerr and Dispatcharr each have one.

## Certificates

cert-manager has a `letsencrypt-cloudflare` `ClusterIssuer` using Cloudflare
DNS-01. Nothing requests a certificate from it yet.

## Sign-in

Pocket ID is the OIDC provider. The K3s API server trusts it
(`k3s_server_config.yaml`) with client ID `headlamp`.

| App         | Client ID  | Callback URL                                             | Access                                           |
| ----------- | ---------- | -------------------------------------------------------- | ------------------------------------------------ |
| Headlamp    | `headlamp` | `https://headlamp.ciansheehy.co/oidc-callback`           | `admins` and `regular` groups                    |
| Flux web UI | `flux`     | `https://flux.ciansheehy.co/oauth2/callback`             | `admins` and `regular`, see [GitOps](./006-gitops.md#web-ui) |
| Gatus       | `gatus`    | `https://status.ciansheehy.co/authorization-code/callback` | `admins` only, enforced in Pocket ID             |
| Home Assistant | `homeassistant` (public client) | `https://home.ciansheehy.co/auth/oidc/callback` | `admins` as administrators, `regular` as users |
| Tinyauth    | `tinyauth` | `https://auth.ciansheehy.co/api/oauth/callback/pocketid` | Per app, see [below](#apps-behind-tinyauth)      |

### Gatus is admins only

Gatus does not read groups, so nothing in this repository limits who can sign
in. The restriction lives on the `gatus` client in Pocket ID:

1. Open the `gatus` OIDC client in the Pocket ID admin UI.
2. Under **Allowed User Groups**, select only `admins` and save.
3. Check that the client shows as **Restricted**. An unrestricted client lets
   any Pocket ID user in.

Repeat this if the client is ever recreated. Someone removed from `admins` keeps
access until their Gatus session ends, up to 8 hours, or Gatus restarts. The
health badges and uptime figures are served without a login.

Sign in through the hostname, because the LAN address cannot complete a login.
Gatus also needs to reach Pocket ID when it starts, and exits if it cannot.

### Apps behind Tinyauth

Apps without their own OIDC support sit behind Traefik (`gitops/apps/traefik`),
which asks Tinyauth (`gitops/apps/tinyauth`) to check each request. Tinyauth
signs people in with Pocket ID.

To protect another app:

1. Add its three `TINYAUTH_APPS_<NAME>_*` lines to
   `gitops/apps/tinyauth/apps.yaml`. An app that is not listed is denied.
2. Add an `Ingress` like `gitops/apps/media-system/nzbget/ingress.yaml`. The
   `tinyauth-protect@kubernetescrd` middleware is what enforces the login, so an
   Ingress without it is public.
3. In the Cloudflare dashboard, route the hostname to
   `http://traefik.traefik.svc.cluster.local:80`.

Only the public hostname is protected. A `LoadBalancer` address still reaches
the app directly, so remove it once the hostname works. Rules are kept in the
ConfigMap and not in Ingress annotations, because Tinyauth drops annotation
rules without failing if it cannot reach the Kubernetes API when it starts.

### Home Assistant sign-in

The `install-oidc` init container installs
[hass-oidc-auth](https://github.com/christiaangoossens/hass-oidc-auth). To update
it, change `OIDC_VERSION` and `OIDC_SHA256` together. If the download fails, Home
Assistant still starts and the password login still works.

Groups are only applied when an account is first created.

## Health checks and alerts

- gatus-sidecar creates a Gatus endpoint for every Service, Ingress and
  HTTPRoute. A `MutatingAdmissionPolicy` adds an ntfy alert to each Service
  that does not define its own. Opt a service out with the annotation
  `gatus.home-operations.com/enabled: "false"`.
- Gatus, Flux image updates and NZBGet all publish to the `homelab` ntfy
  topic.
- Beszel collects host and SMART metrics from `pi4-server` and `rpi5-worker`.
