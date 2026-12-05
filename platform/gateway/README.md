# Phase 3 – Traffic (Gateway API with Envoy Gateway)

| Step | What | Status |
|---|---|---|
| **3a** | Envoy Gateway + one shared Gateway on the Mac's port **8880**; first route: Argo CD UI | ← this step |
| 3b | Keycloak routes: `login.ring0.localtest.me` (public paths) and `admin.ring0.localtest.me` (admin console) | |
| 3c | Keycloak `hostname` / `hostname-admin` / `proxy-headers` to match the routes | |
| 3d | Admin/engine split: `keycloak-admin` (1 pod) + `keycloak-engine` (2 pods), one DB, one cache cluster | |

## How a request gets in
```
Browser http://argocd.localtest.me:8880
  │  *.localtest.me → 127.0.0.1 (public DNS, no /etc/hosts edits)
  ▼
Mac :8880 ──kind extraPortMappings──► control-plane node :80 ──hostPort──► Envoy pod :8080
  ▼
Gateway "platform-gw" (listener http :8080) ──HTTPRoute by hostname──► Service (argocd-server, keycloak-...)
```
- **Gateway API** = the Kubernetes standard for traffic in (successor of Ingress): `GatewayClass` (which
  implementation), `Gateway` (the entry point and its listeners), `HTTPRoute` (hostname/path → Service).
- **Envoy Gateway** = the implementation: a controller that turns those resources into Envoy proxy pods and config.
- The `EnvoyProxy` resource adapts Envoy to kind on a Mac (no LoadBalancer): ClusterIP service, Envoy pinned to the
  control-plane node, `hostPort: 80` on the listener port 8080.

## Files
```
argocd/apps/repo-envoyproxy-oci.yaml    Argo CD repository: docker.io/envoyproxy is an OCI Helm registry
argocd/apps/gateway-envoy.yaml          Envoy Gateway Helm chart v1.10.0 (CRDs + controller), sync-wave -5
argocd/apps/gateway-config.yaml         this folder, sync-wave -3
platform/gateway/envoyproxy-kind.yaml   EnvoyProxy: ClusterIP, control-plane node, hostPort 80 → 8080
platform/gateway/gatewayclass.yaml      GatewayClass "eg" → Envoy Gateway + EnvoyProxy kind-hostport
platform/gateway/gateway.yaml           Gateway "platform-gw": HTTP listener :8080, routes from all namespaces
platform/gateway/route-argocd.yaml      HTTPRoute argocd.localtest.me → argocd-server:80
```

## 3a – Steps
1. Push (that's the deployment):
   ```
   git add argocd/apps platform/gateway && git commit -m "Phase 3a: Envoy Gateway + Argo CD route" && git push
   argocd app get root --refresh
   kubectl -n argocd get applications          # gateway-envoy, gateway-config → Synced / Healthy
   ```
2. Check the pieces, in order:
   ```
   kubectl get gatewayclass eg                                   # ACCEPTED True
   kubectl -n envoy-gateway-system get gateway platform-gw       # PROGRAMMED True
   kubectl -n envoy-gateway-system get pods -o wide              # envoy-gateway-... and envoy-envoy-gateway-system-platform-gw-...
                                                                 # the second one on kc-lab-control-plane
   kubectl -n argocd get httproute argocd -o jsonpath='{.status.parents[0].conditions[*].type}'; echo   # Accepted ResolvedRefs
   ```
3. Test without the browser, then with it:
   ```
   curl -sI http://argocd.localtest.me:8880 | head -1          # HTTP/1.1 200 OK
   ```
   Browse **http://argocd.localtest.me:8880** → Argo CD login. The port-forward script is no longer needed for the UI.

## Troubleshooting (3a)
| Symptom | Check |
|---|---|
| `gateway-envoy` **ComparisonError** about the chart / OCI | `repo-envoyproxy-oci` Secret synced? `argocd repo list` should show `docker.io/envoyproxy` (type helm, OCI) |
| `gateway-config` **SyncFailed**: "no matches for kind Gateway/EnvoyProxy" | CRDs not there yet – wait for `gateway-envoy` to be Healthy, then `argocd app sync gateway-config` |
| Gateway **PROGRAMMED False** | `kubectl -n envoy-gateway-system describe gateway platform-gw` → Conditions; controller log: `kubectl -n envoy-gateway-system logs deploy/envoy-gateway` |
| Envoy pod `Pending` | It must run on the control-plane node: nodeSelector `ingress-ready=true` + toleration; `kubectl describe pod` → Events |
| `curl` → connection refused / reset on 8880 | Envoy container port must be 8080 with hostPort 80: `kubectl -n envoy-gateway-system get pod -l gateway.envoyproxy.io/owning-gateway-name=platform-gw -o jsonpath='{.items[0].spec.containers[0].ports}'` |
| `curl` → 404 | Route not attached or hostname differs: `kubectl -n argocd describe httproute argocd` |
| `argocd.localtest.me` doesn't resolve (some routers/DNS filters block it) | `curl -sI -H 'Host: argocd.localtest.me' http://127.0.0.1:8880`; or add `127.0.0.1 argocd.localtest.me` to `/etc/hosts` |
