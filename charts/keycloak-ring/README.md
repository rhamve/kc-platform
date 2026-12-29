# keycloak-ring (Helm chart)

One ring = one PostgreSQL cluster (CloudNativePG) + one Keycloak cluster (Keycloak Operator), in the ring's namespace.
Rings differ only in their values file: `values-ring0.yaml` now; `values-ring1.yaml`, blue/green later.

| Template | Creates | Operator that runs it |
|---|---|---|
| `postgres-cluster.yaml` | `Cluster` kc-db (sync-wave 0) | CloudNativePG → pods kc-db-N, services kc-db-rw/-ro, secret kc-db-app |
| `keycloak.yaml` | `Keycloak` keycloak-admin + keycloak-engine (sync-wave 1) | ring's Keycloak Operator → StatefulSets, services `<name>-service`, secrets `<name>-initial-admin` |
| `networkpolicy.yaml` | `NetworkPolicy` keycloak-ring | – (all Keycloak pods of the ring share cluster ports 7800/57800) |
| `configcli-configmap.yaml` + `configcli-job.yaml` | `ConfigMap` keycloak-realm-config + `Job` keycloak-config (PostSync) | keycloak-config-cli → Admin REST API of the admin pod (Phase 4, `realms/`) |
| `httproutes.yaml` | `HTTPRoute` keycloak-login → engine, keycloak-admin → admin | Envoy Gateway |

Deployed by the Argo CD app `argocd/apps/ring0.yaml`. Render locally:
```
helm template ring0 charts/keycloak-ring -f charts/keycloak-ring/values-ring0.yaml
```
