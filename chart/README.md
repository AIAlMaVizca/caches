# Package Cache Services — Helm Chart

Reduces network traffic for the cluster by running local proxy caches for apt, pip, and npm. Instead of every node and container pulling packages from the internet, each cache fetches once and serves locally.

## Quick Start

```bash
helm upgrade --install caches ./chart \
  --namespace cache --create-namespace \
  --set domain=cache.almavizca.xyz \
  --set tls.clusterIssuer=rpi-certs
```

All three services (apt, pip, npm) start by default. Disable individual services with `--set apt.enabled=false` etc.

## Values

| Parameter | Default | Description |
|-----------|---------|-------------|
| `domain` | `""` | Required. Domain suffix for ingress hostnames (e.g., `cache.almavizca.xyz` → `apt.cache.almavizca.xyz`) |
| `ingressClassName` | `traefik` | Ingress class |
| `tls.enabled` | `true` | Enable TLS via cert-manager |
| `tls.clusterIssuer` | `""` | Required if TLS enabled. cert-manager ClusterIssuer name |
| | | |
| `apt.enabled` | `true` | Deploy apt-cacher-ng |
| `apt.image.repository` | `sameersbn/apt-cacher-ng` | |
| `apt.service.port` | `3142` | |
| `apt.persistence.enabled` | `true` | Persistent cache storage |
| `apt.persistence.size` | `10Gi` | |
| | | |
| `pip.enabled` | `true` | Deploy pip cache proxy |
| `pip.image.repository` | `krahser/pip-cache` | |
| `pip.service.port` | `3141` | |
| | | |
| `npm.enabled` | `true` | Deploy npm proxy cache |
| `npm.image.repository` | `folha/npm-proxy-cache` | |
| `npm.service.port` | `8080` | |
| `npm.persistence.enabled` | `false` | Ephemeral by default |
| | | |
| `config.apt.host` | `""` | Override default in-cluster service DNS |
| `config.apt.extraLines` | `['Acquire::HTTPS::Proxy "false";']` | Extra apt config lines |
| `config.pip.host` | `""` | Override default in-cluster service DNS |
| `config.npm.host` | `""` | Override default in-cluster service DNS |

## Proxy Configs

The chart generates a ConfigMap `proxy-configs` with three files:

- **01proxy** — apt config, mount to `/etc/apt/apt.conf.d/`
- **pip.conf** — pip config, mount to `/root/.pip/pip.conf`
- **npmrc** — npm config, mount to `~/.npmrc`

Each points to the in-cluster service DNS by default. Override via `config.<service>.host` to target an external cache server.

## Example: ArgoCD Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: caches
  namespace: argocd
spec:
  project: infra
  source:
    repoURL: git@gitlab.com:inthependiente/caches.git
    targetRevision: main
    path: chart
  destination:
    server: https://kubernetes.default.svc
    namespace: cache
  syncPolicy:
    automated: { prune: true, selfHeal: true }
    syncOptions:
      - CreateNamespace=true
```