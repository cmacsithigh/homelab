# Setup k3s cluster

Run the playbooks in order: prepare the nodes, install the pinned K3s server
version, apply its configuration, then join the agents.

```bash
ansible-playbook ./ansible/playbooks/k3s/k3s_init.yaml
ansible-playbook ./ansible/playbooks/k3s/k3s_server_version.yaml
ansible-playbook ./ansible/playbooks/k3s/k3s_server_config.yaml
ansible-playbook ./ansible/playbooks/k3s/k3s_agents.yaml
```

| Playbook                  | Hosts         | What it does                                                                 |
| ------------------------- | ------------- | ---------------------------------------------------------------------------- |
| `k3s_init.yaml`           | `k3s`         | Adds the cgroup kernel options to the Raspberry Pi cmdline and reboots       |
| `k3s_server_version.yaml` | `k3s_server`  | Installs or upgrades the server to the pinned `k3s_version`                  |
| `k3s_server_config.yaml`  | `k3s_server`  | Writes `/etc/rancher/k3s/config.yaml` and restarts K3s if it changed         |
| `k3s_agents.yaml`         | `rpi5-worker` | Joins the agent using the server's join token and enables strict ARP         |

The server configuration disables `servicelb` and `traefik` (MetalLB provides
load balancers), enables `ipvs-strict-arp` for MetalLB, and points the API
server at Pocket ID for OIDC (`https://pocketid.ciansheehy.co`, client
`headlamp`). The cluster uses the default K3s networking (flannel and
kube-proxy).

After the first install, K3s versions are kept current by the
system-upgrade-controller plans in `gitops/apps/system-upgrade`, which follow
the `stable` channel on weekdays between 02:00 and 04:00 UTC.

## Set up the local machine

Fetch the kubeconfig to `~/.kube/config` and install `kubectl`, `helm` and
`kubecolor` locally:

```bash
ansible-playbook ./ansible/playbooks/local_setup.yaml
```

This overwrites `~/.kube/config`. Back it up first if it holds other contexts.

## Install Flux

```bash
ansible-playbook ./ansible/playbooks/install_flux_operator.yaml
```

See [GitOps with Flux](./006-gitops.md) for what this installs and the secrets
it needs.

## Keep the hosts up to date

```bash
ansible-playbook ./ansible/playbooks/update.yaml
```

This upgrades packages on the `k3s` hosts one at a time, installs `nfs-common`
and reboots a host when the upgrade requires it.
