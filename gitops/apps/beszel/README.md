# Beszel

Flux installs the Beszel Hub and two node-pinned Beszel Agent Deployments in the
`beszel` namespace. The Hub is exposed at `http://192.168.18.205:8090`; its
data is stored on `nfs-internal-ssd`.

The agents read the Hub-generated SSH public key and authentication token from
a Kubernetes Secret named `beszel-agent-auth`, with keys `ssh-key` and `token`.
Both agents use the Hub public key and a universal agent token from
**Settings > Tokens**. After Flux has created the namespace and Hub, access the
Hub with:

```sh
kubectl port-forward -n beszel svc/beszel-hub 8090:8090
```

Create the initial Hub account, then use **Add System** to get the public key
and **Settings > Tokens** to create a universal agent token. Create the Secret
without committing credentials to this repository:

```sh
kubectl create secret generic beszel-agent-auth \
  --namespace beszel \
  --from-literal=ssh-key='<public-key-from-beszel>' \
  --from-literal=token='<token-from-beszel>'
```

The `beszel-agent-pi4` Deployment is pinned to `pi4-server` and exposes
`/dev/sda` and `/dev/sdb` for SMART. The `beszel-agent-rpi5` Deployment is
pinned to `rpi5-worker` and exposes `/dev/nvme0` and `/dev/nvme1`. Both use the
Alpine agent image, host networking, dedicated 100 MiB PVCs on
`nfs-internal-ssd`, and the privileged access required by the device mappings.
Their `SMART_DEVICES`
settings specify the device paths and types; the block-device mappings are
still required. They listen on port `45876` and connect to
`http://beszel-hub.beszel.svc.cluster.local:8090`.

These agents report host and SMART metrics. They do not expose Kubernetes
workloads from the cluster's containerd runtime as Beszel container metrics.
Flux image automation tracks numeric Beszel Agent tags ending in `-alpine`.
