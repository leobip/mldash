# mldash architecture

Interactive diagram: [`mldash-architecture.html`](mldash-architecture.html) (standalone, open in a browser; dark/light theme, guided views, export).

Basis: commit `3e3179925e3c1401affb43f918672c7e13fb99fe` (clean worktree). Every component in the diagram cites file and line ranges at that revision. The candidate JSON that produced it is [`mldash-architecture.candidate.json`](mldash-architecture.candidate.json). Source links are `local-only` because the `origin` remote is SSH (`git@github.com:leobip/mldash.git`).

## Overview

mldash is a **read-only observability server** for ML workloads on Kubernetes. One Go binary (`cmd/server`) does four things:

1. **Collects** cluster state. Four collectors call `List` every 30 s (nodes + pods, pod→node map, non-notebook GPU workloads, ResourceQuotas) and one dynamic informer watches `kubeflow.org/v1` Notebooks (push events).
2. **Caches** it in an in-memory `Store` (RWMutex-protected maps). Nothing is persisted.
3. **Aggregates** on request: GPU inventory per accelerator type, namespace CPU/RAM usage vs quota, filtered notebook and workload lists.
4. **Serves** a server-rendered dashboard (`/`, Go `html/template` embedded with `go:embed`, `<meta http-equiv="refresh" content="30">`, filters as plain GET forms) and a JSON API (`/api/gpus|nodes|notebooks|workloads|quotas`) plus `/health`.

A page request never calls the cluster; it reads the cache.

### Components

| Component              | Responsibility                                                                                                                                          | Evidence                                          |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| Bootstrap              | Load env/`.env` config, build clientset + dynamic client (kubeconfig), create Store, start collectors, build router, graceful shutdown                  | `cmd/server/main.go`, `internal/config/config.go` |
| Node refresher         | `List` nodes and active pods every 30 s; sum container requests per node                                                                                | `internal/watchers/nodes.go`                      |
| Pod-node refresher     | List pods in namespaces matching `KUBEFLOW_NS_PREFIX`; build pod→node map                                                                               | `internal/watchers/podnodes.go`                   |
| GPU workload refresher | List pods cluster-wide, skip Kubeflow-prefixed namespaces, keep pods that request GPUs                                                                  | `internal/watchers/gpuworkloads.go`               |
| Notebook informer      | Dynamic informer on Notebooks; derives status, GPU count, CPU/mem requests, creator, accelerator                                                        | `internal/watchers/notebooks.go`                  |
| Quota refresher        | `List` ResourceQuotas for namespaces that have notebooks plus `GPU_NAMESPACES`; starts after the notebook cache syncs                                   | `internal/watchers/resourcequotas.go`             |
| Cache Store            | In-memory nodes, notebooks, pod→node, workloads, quotas                                                                                                 | `internal/cache/store.go`                         |
| HTTP API               | chi router (Logger, Recoverer), handlers, aggregation (`computeGPUs`, `computeNamespaceQuotas`), JSON writer                                            | `internal/api/router.go`, `handlers.go`           |
| Dashboard page         | `web/templates/index.html`, embedded                                                                                                                    | `web/embed.go`, `main.go:83-114`                  |
| Read-only RBAC         | Namespace `mldash-system`, ServiceAccount, ClusterRole (`list` nodes, namespaces, pods, resourcequotas; `get/list/watch` notebooks), ClusterRoleBinding | `deploy/rbac.yaml`                                |
| Build and publish      | GitHub Actions builds `Dockerfile` (distroless, nonroot) for amd64+arm64 and pushes to `ghcr.io/leobip/mldash` on `main`, `dev` and `*.*.*` tags        | `.github/workflows/build-push.yml`, `Dockerfile`  |

`Dockerfile.local` (alpine + kubectl + kubelogin) exists only so an exec-based/OIDC kubeconfig works in a local container. It is not part of the published image and is not drawn.

### Main flows

- **Request:** browser/curl → HTTP API → (reads Store) → HTML via template, or JSON.
- **Collection:** each collector → Kubernetes API (`list`/`watch`) → Store (`Set*`).
- **Access:** the cluster authorizes the ServiceAccount through the read-only ClusterRole.

## Verified vs assumed

**Verified in source:** all components, the 30 s cadence, the informer, the startup order (quotas after notebook sync), the routes, the 30 s browser refresh, the RBAC verbs, the CI trigger and image tags.

**Not drawn because not evidenced in the repo:**

- Where and how the binary runs (no Deployment, Service or Ingress; `deploy/` contains only `rbac.yaml`). The build pipeline ends at the registry; no edge to a runtime is drawn.
- Any authentication, TLS or network policy in front of the HTTP server.
- Whether the ServiceAccount token (in-cluster) or a kubeconfig is used in production. The code supports both through `clientcmd`; which one is used cannot be known from the repo.

## Architectural gaps and points to clarify

Code-level, all verified:

1. **Freshness is not visible.** The footer's `Updated` is the render time (`handlers.go:168`), not data age. A failed refresh only logs and the old data keeps being served.
2. **Stale entries are never removed.** `Store` has `SetPodNode` and `SetQuota` but no delete for either, so pods and namespaces that disappear stay in the cache. Nodes, workloads and notebooks are deleted correctly.
3. **Duplicated API load.** The node refresher (`nodes.go:40`) and the GPU workload refresher (`gpuworkloads.go:37`) each list every pod in the cluster every 30 s, and the pod-node refresher lists per namespace. A shared pod informer would remove the duplication. Whether this matters depends on cluster size; it has not been measured.
4. **Health is unconditional.** `/health` always returns 200 (`handlers.go:51-54`); there is no readiness tied to a successful first sync or recent refresh.
5. **Test coverage is partial.** Tests exist for formatting, node usage and notebook parsing. Handlers/aggregation, cache, quota, pod-node and GPU workload logic have none, and the CI workflow builds and pushes the image without running `go test`.
6. **Small inconsistencies.** `go.mod` lists `godotenv` as `// indirect` although `config.go` imports it directly; the `GPUTypeLabel` comment mentions `nvidia.com/gpu.product` while the default is `accelerator`; the line numbers in the README's "tracing `GPUCount`" example no longer match `main.go`.

Outside the repo, need an answer from whoever operates it:

7. **Deployment topology and exposure** (see above).
8. **Access control on the dashboard.** The dashboard lists users, namespaces and node placement. If it is reachable beyond the platform team, protection must come from the platform.
9. **RBAC scope.** A ClusterRoleBinding is required because nodes and Notebooks are read cluster-wide (stated in `rbac.yaml`); it also grants cluster-wide `list` on pods.

## Reproduce

The diagram was generated with Archify from `mldash-architecture.candidate.json`:

```bash
node <archify>/bin/archify.mjs finalize architecture \
  docs/architecture/mldash-architecture.candidate.json \
  docs/architecture/mldash-architecture.html \
  --repo-root . --quality showcase
```

`*.finalize.json` and `*.finalize-summary.json` next to it are the validation receipts. Automated checks passed (schema, delivery, artifact, browser) and a screenshot review of the layout was done.

`I haven't had time to review and research the topic.`
