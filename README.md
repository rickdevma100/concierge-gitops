# concierge-gitops

GitOps control plane for the Multi-Tenant Hermes Personal Concierge platform.

## Bootstrap Order

```bash
kubectl apply -f bootstrap/platform-project.yaml
kubectl apply -f bootstrap/root-app.yaml
```

## How Per-Tenant Isolation Works

1. `onboard-concierge-tenant` Argo Workflow provisions tenant-scoped OpenBao secrets/policies and a dedicated MinIO bucket + IAM user, then commits `environments/tenants/<slug>/tenant.yaml` and `values.yaml` to this repository (zero plaintext secrets).
2. `apps/tenant-bootstrap-appset.yaml` (running in `project: concierge-platform`) renders `concierge-tenant-bootstrap`, creating:
   - `Namespace: concierge-<slug>`
   - `AppProject: concierge-<slug>` (with `clusterResourceWhitelist: []` and destination strictly limited to `concierge-<slug>`).
3. `apps/tenant-silo-appset.yaml` renders `Application: tenant-<slug>` assigned to `project: concierge-<slug>`, deploying PostgreSQL (`pgvector`), Redis, hardened Hermes Agent, Core 4 MCP Suite, Approval Gate, `ExternalSecret`, and default-deny `NetworkPolicy`.
