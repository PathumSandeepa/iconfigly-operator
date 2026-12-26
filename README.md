# iconfigly-operator

Kubernetes Operator for **iconfigly** — reconciles `ServiceConfigBinding` Custom Resources (`k8s.iconfigly.dev/v1alpha1`) into native Kubernetes `ConfigMap` and `Secret` objects, triggers zero-downtime rolling restarts when approved config or secret versions change, and reports replica drift back to `iconfigly-api`.

> **Status:** Planned / scaffolding repository — scheduled for activation in **Phase 5** of the iconfigly engineering roadmap. See the [Phase 5 Engineering Blueprint](https://github.com/PathumSandeepa/iconfigly-docs/blob/main/phases/Phase%205%20Engineering%20Blueprint.md) for the full design.

---

## Planned Architecture (Phase 5)

- **Custom Resource Definition (`ServiceConfigBinding`)**: Binds a Kubernetes `Deployment` or `StatefulSet` to an iconfigly `(project, service, environment)` tuple without modifying application code or importing an SDK.
- **ETag Conditional Reconciliation**: Polls `GET /api/v1/runtime/bundle` using `If-None-Match` (`304 Not Modified`) to minimize API and OpenBao load.
- **Native `ConfigMap` & `Secret` Sync**: Creates and updates deterministic Kubernetes `ConfigMap` and `Secret` objects from the active `RuntimeBundle`.
- **Annotation-Driven Rolling Restarts**: Triggers zero-downtime workload rollouts when a Change Request or OpenBao secret rotation updates the bundle checksum.
- **Replica Drift Reporting**: Reports actual Pod template checksums and ready replica counts back to `POST /api/v1/k8s/reconcile-report`.

---

## Planned Layout

```text
cmd/manager/main.go                                 # controller-runtime Manager & health probes (:8081)
api/v1alpha1/                                       # ServiceConfigBinding CRD types & DeepCopy
config/
├── crd/k8s.iconfigly.dev_serviceconfigbindings.yaml
├── rbac/role.yaml                                  # Least-privilege RBAC manifests
└── samples/                                        # Sample ServiceConfigBinding manifest
internal/
├── controlplane/                                   # iconfigly-api client (bundle ETag & reconcile report)
└── controller/                                     # Reconcile loop, syncer & rollout inspector
Dockerfile                                          # Multi-stage static Go build on distroless:nonroot
```

---

## Related Repositories

- [iconfigly-infra](https://github.com/PathumSandeepa/iconfigly-infra) — Local stack, `kind` cluster config & Helm chart (Phase 5)
- [iconfigly-api](https://github.com/PathumSandeepa/iconfigly-api) — Go modular monolith control-plane API
- [iconfigly-web](https://github.com/PathumSandeepa/iconfigly-web) — Next.js control plane console
- [iconfigly-docs](https://github.com/PathumSandeepa/iconfigly-docs) — Documentation & Phase 1–9 engineering blueprints

---

## License

MIT License.
