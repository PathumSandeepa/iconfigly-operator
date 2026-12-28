<div align="center">

# iconfigly-operator

**Kubernetes Operator reconciling `ServiceConfigBinding` CRDs into native `ConfigMap` and `Secret` objects for iconfigly.**

[![Tag](https://img.shields.io/badge/tag-v0.1.1-A7F175?style=flat-square&labelColor=0e1318)](https://github.com/PathumSandeepa/iconfigly-operator/tags)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-controller--runtime-326CE5?style=flat-square&logo=kubernetes&logoColor=white&labelColor=0e1318)](https://kubernetes.io/)
[![Go](https://img.shields.io/badge/Go-1.27.2-00ADD8?style=flat-square&logo=go&logoColor=white&labelColor=0e1318)](https://go.dev/)
[![License: MIT](https://img.shields.io/badge/license-MIT-white?style=flat-square&labelColor=0e1318)](https://opensource.org/licenses/MIT)

[Live Docs](https://pathumsandeepa.github.io/iconfigly-docs/roadmap) | [Backend API](https://github.com/PathumSandeepa/iconfigly-api) | [Local Stack](https://github.com/PathumSandeepa/iconfigly-infra)

</div>

---

## Overview

`iconfigly-operator` enables **zero-code Kubernetes configuration and secret synchronization** for **iconfigly**. Workloads receive approved configurations and OpenBao secrets as native Kubernetes `ConfigMap` and `Secret` objects without importing an SDK or changing application code.

```mermaid
flowchart LR
    CRD["ServiceConfigBinding CRD\n(k8s.iconfigly.dev/v1alpha1)"] --> Op["iconfigly-operator\n(Reconcile Loop)"]
    Op -->|"GET /api/v1/runtime/bundle\n(If-None-Match ETag)"| API["iconfigly-api"]
    Op -->|"Sync"| CM["ConfigMap & Secret"]
    Op -->|"Rolling Restart"| Dep["Deployment / StatefulSet"]
    Op -->|"POST /api/v1/k8s/reconcile-report"| API
```

---

## Capabilities (Scaffold)

- **`ServiceConfigBinding` CRD (`k8s.iconfigly.dev/v1alpha1`)**: Declaratively binds a Kubernetes workload to an iconfigly `(project, service, environment)` tuple.
- **ETag Conditional Reconciliation**: Uses `If-None-Match` (`304 Not Modified`) to minimize API and OpenBao traffic during continuous reconciliation.
- **Deterministic `ConfigMap` & `Secret` Sync**: Creates and updates native Kubernetes objects directly from the approved `RuntimeBundle`.
- **Annotation-Driven Rolling Restarts**: Triggers zero-downtime `Deployment` / `StatefulSet` rollouts automatically when bundle checksums change.
- **Replica & Pod Drift Reporting**: Reports ready replica counts and applied bundle checksums back to `iconfigly-api`.

---

## CLI & SDK Alternatives

When workloads run outside Kubernetes or want direct in-process config access:

- **[`iconfigly-cli`](https://github.com/PathumSandeepa/iconfigly-cli)**: Terminal tool that runs local commands with configs and OpenBao secrets injected in memory (no `.env` files on disk), inspects service context, diffs environments, and launches `psql` with ephemeral credentials.
- **[`iconfigly-sdk-js`](https://github.com/PathumSandeepa/iconfigly-sdk-js)**: Zero-dependency Node.js and TypeScript SDK (`@iconfigly/sdk`) with typed getters, conditional `ETag` polling, update/rotation events, and graceful deregistration.
- **[`iconfigly-sdk-go`](https://github.com/PathumSandeepa/iconfigly-sdk-go)**: Zero-dependency Go SDK using `atomic.Pointer` for lock-free reads, jittered heartbeats, and `Close(ctx)` deregistration.
- **[`iconfigly-sdk-ja`](https://github.com/PathumSandeepa/iconfigly-sdk-ja)**: Java 21 client and Spring Boot 3.4 starter that loads runtime config into Spring's `Environment` and normalizes keys for `@Value` and `@ConfigurationProperties`.

---

## Planned Repository Layout

```text
cmd/manager/main.go                                   # controller-runtime Manager & probes (:8081)
api/v1alpha1/                                         # ServiceConfigBinding CRD types & DeepCopy
config/
├── crd/k8s.iconfigly.dev_serviceconfigbindings.yaml  # OpenAPI v3 structural CRD manifest
├── rbac/role.yaml                                    # Least-privilege RBAC rules
└── samples/                                          # Example ServiceConfigBinding manifests
internal/
├── controlplane/                                     # Typed HTTP client for iconfigly-api
└── controller/                                       # Reconcile loop, syncer & rollout inspector
Dockerfile                                            # Multi-stage static Go build (distroless:nonroot)
```

---

## Ecosystem

| Repository | Role |
| :--- | :--- |
| [**iconfigly-operator**](https://github.com/PathumSandeepa/iconfigly-operator) | Kubernetes Operator (this repo) |
| [iconfigly-infra](https://github.com/PathumSandeepa/iconfigly-infra) | Local stack, `kind` cluster config & Helm chart |
| [iconfigly-api](https://github.com/PathumSandeepa/iconfigly-api) | Go 1.27 modular monolith control-plane API |
| [iconfigly-web](https://github.com/PathumSandeepa/iconfigly-web) | Next.js 16 web console |
| [iconfigly-docs](https://github.com/PathumSandeepa/iconfigly-docs) | Marketing site, docs & engineering blueprints |
| [iconfigly-cli](https://github.com/PathumSandeepa/iconfigly-cli) | Cross-platform Go CLI (`iconfigly run` zero-disk injection) |
| [iconfigly-sdk-js](https://github.com/PathumSandeepa/iconfigly-sdk-js) | Zero-dependency Node.js / TypeScript SDK (`@iconfigly/sdk`) |
| [iconfigly-sdk-go](https://github.com/PathumSandeepa/iconfigly-sdk-go) | Zero-dependency Go SDK (`atomic.Pointer` snapshots) |
| [iconfigly-sdk-ja](https://github.com/PathumSandeepa/iconfigly-sdk-ja) | Java 21 client & Spring Boot 3.4 Starter SDK |

---

## License

MIT License.
