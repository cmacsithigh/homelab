# Beszel

Flux installs the Beszel Hub and a Beszel Agent DaemonSet in the `beszel`
namespace. The Hub is exposed at `http://192.168.18.205:8090`; its data is
stored on `nfs-internal-ssd`.

The agent chart expects the Hub-generated SSH public key and authentication
token in a Kubernetes Secret named `beszel-agent-auth`, with keys `ssh-key`
and `token`. Because the DaemonSet uses the same credentials on every node,
use the public key shown when adding a system and a universal agent token from
the Hub's **Settings > Tokens** page. A token scoped to one system will not
authenticate all DaemonSet agents. After Flux has created the namespace and
Hub, access the Hub with:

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

The DaemonSet uses host networking for node network metrics, cluster DNS for
service discovery, and listens on port `45876`. It connects to the Hub using
`http://beszel-hub.beszel.svc.cluster.local:8090`.
