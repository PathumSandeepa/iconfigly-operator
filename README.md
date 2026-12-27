<div align="center">

# iconfigly-operator

**Kubernetes Operator reconciling `ServiceConfigBinding` CRDs into native `ConfigMap` and `Secret` objects for iconfigly.**

[![Status](https://img.shields.io/badge/status-Phase_5_scaffold-08D9F2?style=flat-square&labelColor=0e1318)](https://github.com/PathumSandeepa/iconfigly-docs/blob/main/phases/Phase%205%20Engineering%20Blueprint.md)
[![Tag](https://img.shields.io/badge/tag-v0.1.0-A7F175?style=flat-square&labelColor=0e1318)](https://github.com/PathumSandeepa/iconfigly-operator/tags)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-controller--runtime-326CE5?style=flat-square&logo=kubernetes&logoColor=white&labelColor=0e1318)](https://kubernetes.io/)
[![Go](https://img.shields.io/badge/Go-1.27.2-00ADD8?style=flat-square&logo=go&logoColor=white&labelColor=0e1318)](https://go.dev/)
[![License: MIT](https://img.shields.io/badge/license-MIT-white?style=flat-square&labelColor=0e1318)](https://opensource.org/licenses/MIT)

[Phase 5 Blueprint](https://github.com/PathumSandeepa/iconfigly-docs/blob/main/phases/Phase%205%20Engineering%20Blueprint.md) &middot; [Live Docs](https://pathumsandeepa.github.io/iconfigly-docs/roadmap) &middot; [Backend API](https://github.com/PathumSandeepa/iconfigly-api)

</div>

---

## Overview

`iconfigly-operator` is the 9th and final repository in the **iconfigly** ecosystem. Activated in **Phase 5**, it enables **zero-code Kubernetes configuration and secret synchronization** — workloads receive approved configurations and OpenBao secrets as native Kubernetes `ConfigMap` and `Secret` objects without importing an SDK or changing application code.

```mermaid
flowchart LR
    CRD["ServiceConfigBinding CRD\n(k8s.iconfigly.dev/v1alpha1)"] --> Op["iconfigly-operator\n(Reconcile Loop)"]
    Op -->|"GET /api/v1/runtime/bundle\n(If-None-Match ETag)"| API["iconfigly-api"]
    Op -->|"Sync"| CM["ConfigMap & Secret"]
    Op -->|"Rolling Restart"| Dep["Deployment / StatefulSet"]
    Op -->|"POST /api/v1/k8s/reconcile-report"| API
```

---

## Planned Capabilities (Phase 5)

- **`ServiceConfigBinding` CRD (`k8s.iconfigly.dev/v1alpha1`)**: Declaratively binds a Kubernetes workload to an iconfigly `(project, service, environment)` tuple.
- **ETag Conditional Reconciliation**: Uses `If-None-Match` (`304 Not Modified`) to minimize API and OpenBao traffic during continuous reconciliation.
- **Deterministic `ConfigMap` & `Secret` Sync**: Creates and updates native Kubernetes objects directly from the approved `RuntimeBundle`.
- **Annotation-Driven Rolling Restarts**: Triggers zero-downtime `Deployment` / `StatefulSet` rollouts automatically when bundle checksums change.
- **Replica & Pod Drift Reporting**: Reports ready replica counts and applied bundle checksums back to `iconfigly-api`.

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
| [**iconfigly-operator**](https://github.com/PathumSandeepa/iconfigly-operator) | Kubernetes Operator *(this repo — Phase 5 scaffold)* |
| [iconfigly-infra](https://github.com/PathumSandeepa/iconfigly-infra) | Local stack, `kind` cluster config & Helm chart (Phase 5) |
| [iconfigly-api](https://github.com/PathumSandeepa/iconfigly-api) | Go 1.27 modular monolith control-plane API |
| [iconfigly-web](https://github.com/PathumSandeepa/iconfigly-web) | Next.js 16 web console |
| [iconfigly-docs](https://github.com/PathumSandeepa/iconfigly-docs) | Marketing site, docs & 9-phase blueprints |
| [iconfigly-cli](https://github.com/PathumSandeepa/iconfigly-cli) | Cross-platform Go CLI |
| [iconfigly-sdk-js](https://github.com/PathumSandeepa/iconfigly-sdk-js) | Zero-dependency Node.js / TypeScript SDK (`@iconfigly/sdk`) |
| [iconfigly-sdk-go](https://github.com/PathumSandeepa/iconfigly-sdk-go) | Zero-dependency Go SDK |
| [iconfigly-sdk-ja](https://github.com/PathumSandeepa/iconfigly-sdk-ja) | Java 21 & Spring Boot 3.4 Starter SDK |

---

## License

MIT License.
