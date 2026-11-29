# pobournex-cluster-ops

GitOps repository for my homelab Kubernetes cluster. [Argo CD](https://argo-cd.readthedocs.io/) watches this repo and automatically syncs each application's manifests to the cluster.

## Cluster

- 3-node K3s cluster (1 control plane, 2 workers) on Proxmox VE
- MetalLB for LoadBalancer IPs and ingress-nginx for HTTP routing (installed separately from this repo)
- Argo CD for continuous delivery, with auto-sync enabled

## Applications

| App | Path | Namespace |
|-----|------|-----------|
| Miniflux (RSS reader, with PostgreSQL) | `apps/miniflux` | `miniflux` |
| Podinfo (demo app) | `apps/podinfo` | `podinfo` |
| Stirling-PDF | `apps/stirling-pdf` | `stirling-pdf` |
| Uptime Kuma | `apps/uptime-kuma` | `uptime-kuma` |

## How it works

1. Each application has its own folder under `apps/` containing its Kubernetes manifests.
2. An Argo CD Application points at that folder on the `main` branch and deploys it to its own namespace.
3. Changes are made by committing to Git. Argo CD detects the new commit and syncs it to the cluster.

## Installing Argo CD

Argo CD **v3.3.2** runs in the `argocd` namespace, installed from the official non-HA manifests (no Helm). Non-HA is enough for a 3-node homelab; the HA manifests run three replicas of each component.

**1. Install**

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.3.2/manifests/install.yaml
```

`--server-side` avoids the "annotation too long" error that the large Argo CD CRDs hit with a client-side apply.

**2. Check that it is running**

```bash
kubectl -n argocd get pods
```

| Pod | Role |
|-----|------|
| `argocd-server` | Web UI and API |
| `argocd-repo-server` | Clones this repo and renders the manifests |
| `argocd-application-controller` | Compares Git with the cluster and syncs |
| `argocd-applicationset-controller` | Generates Applications from templates |
| `argocd-dex-server` | SSO connector (not used yet) |
| `argocd-notifications-controller` | Sync and health notifications |
| `argocd-redis` | Cache |

**3. Expose the UI**

```bash
kubectl -n argocd patch svc argocd-server -p '{"spec":{"type":"LoadBalancer"}}'
kubectl -n argocd get svc argocd-server
```

The Service is `type: LoadBalancer`, which also opens NodePorts (`80:31805`, `443:32630`). Until MetalLB assigns it an IP, the UI is reachable at `https://<any-node-ip>:32630`. The certificate is Argo CD's self-signed one, so the browser shows a warning.

**4. First login**

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d; echo
```

Sign in as `admin` with that password, change it under *User Info → Update password*, then delete the bootstrap Secret:

```bash
kubectl -n argocd delete secret argocd-initial-admin-secret
```

**5. Verify the applications**

```bash
kubectl -n argocd get applications
```

All four report `Synced` and `Healthy`.

## Bootstrap (rebuild from scratch)

Rough order to recreate the cluster from an empty set of nodes:

1. **K3s:** install a server on the control-plane node and join the two workers with the node token. If you use MetalLB, disable K3s's bundled service load balancer (`--disable servicelb`), and `--disable traefik` if you use ingress-nginx instead.
2. **MetalLB:** install it and create an `IPAddressPool` and `L2Advertisement` for a free range on your LAN.
3. **ingress-nginx:** install it with its official manifests or Helm chart.
4. **Argo CD:** follow [Installing Argo CD](#installing-argo-cd) above.
5. **Secrets:** create the Kubernetes Secrets the manifests expect (next section). These are never committed.
6. **Applications:** create one Argo CD Application per folder under `apps/`. Example for Miniflux:
   ```yaml
   apiVersion: argoproj.io/v1alpha1
   kind: Application
   metadata:
     name: miniflux
     namespace: argocd
   spec:
     project: default
     source:
       repoURL: https://github.com/pobournex/pobournex-cluster-ops.git
       path: apps/miniflux
     destination:
       server: https://kubernetes.default.svc
       namespace: miniflux
     syncPolicy:
       automated: {}
       syncOptions:
         - CreateNamespace=true
   ```
   This mirrors the live Applications: auto-sync on, tracking the repo's default branch (`targetRevision` unset), and no `prune` or `selfHeal`, so resources deleted from Git are not removed from the cluster automatically. Repeat for `podinfo`, `stirling-pdf`, and `uptime-kuma`, changing `name`, `path`, and `namespace`. `CreateNamespace=true` matters for `podinfo`, whose manifest does not define its own Namespace.

Argo CD then syncs everything from this repo.

## Secrets

No secrets are stored in this repository. Credentials live in Kubernetes Secrets created directly in the cluster and are referenced from the manifests with `secretKeyRef`.

Miniflux expects a Secret named `miniflux-secrets` in the `miniflux` namespace with two keys:

| Key | Used for |
|-----|----------|
| `db-password` | PostgreSQL password, and Miniflux's database connection |
| `admin-password` | Miniflux admin account password |

Create it before the first sync:

```bash
kubectl create namespace miniflux
kubectl -n miniflux create secret generic miniflux-secrets \
  --from-literal=db-password='<choose-a-password>' \
  --from-literal=admin-password='<choose-a-password>'
```

If the Secret is missing, the Miniflux pods stay in `CreateContainerConfigError` until it exists.

## Storage

The Miniflux PostgreSQL database uses a PersistentVolumeClaim (`local-path`), so data survives pod restarts.

## Stack

Kubernetes (K3s) · Argo CD · MetalLB · ingress-nginx · Proxmox VE · YAML manifests

## History

The cluster and these Argo CD applications have been running since February 2026. This repository was republished in October 2026 with a fresh Git history, after credentials that were in early commits were rotated and moved into Kubernetes Secrets.

## Screenshots

Argo CD showing all four applications Synced and Healthy:

![Argo CD applications](docs/argocd-apps.png)

The detailed views below use Miniflux as the example; the other apps follow the same pattern.

Resource tree for the Miniflux app, including the PostgreSQL PersistentVolumeClaim:

![Miniflux resource tree in Argo CD](docs/miniflux-resource-tree.png)

The 3-node K3s cluster and the running Miniflux pods:

![Cluster nodes and Miniflux pods](docs/cluster-nodes-pods.png)

## Security

Applied per app and managed through Argo CD like everything else in this repo:

- **NetworkPolicies:** default-deny ingress in every app namespace, with explicit allow rules for each app's service port. Miniflux's Postgres only accepts connections from the Miniflux pod.
- **Pod Security Standards:** `baseline` is enforced on Miniflux and Uptime Kuma. `restricted` is enforced on podinfo, which runs non-root with a RuntimeDefault seccomp profile, no privilege escalation and all capabilities dropped. `restricted` warnings stay on for the other namespaces.
- **Pinned images:** podinfo is pinned to a version tag rather than `latest`.

### Known gaps

- Stirling-PDF has no NetworkPolicy yet. It is scaled down while the cluster is memory-constrained and will get one when it is restored.
- Miniflux and Uptime Kuma do not meet `restricted` yet, because their images run as root.
- Egress is not restricted.
- Resource limits and probes are not set on all workloads.
