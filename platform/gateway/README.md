# Phase 3 – Traffic (Gateway API with Envoy Gateway)

| Step | What | Status |
|---|---|---|
| **3a** | Envoy Gateway + one shared Gateway on the Mac's port **8880**; first route: Argo CD UI | ✅ done – first try (`curl` → 200 OK) |
| **3b** | Keycloak routes: `login.ring0.localtest.me` (public paths) and `admin.ring0.localtest.me` (admin console) | ✅ done (+ `/admin` redirect, lesson 35) |
| **3c** | Keycloak `hostname` / `hostname-admin` / `proxy-headers` to match the routes | ✅ done (issuer = public URL) |
| **3d** | ← this step: Admin/engine split: `keycloak-admin` (1 pod) + `keycloak-engine` (2 pods), one DB, one cache cluster | |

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

## 3b + 3c – Keycloak through the gateway

Routes and hostname settings only work as a pair, so they go out in one push.

```
http://login.ring0.localtest.me:8880/realms/...     → keycloak-service:8080   (end users, apps, tokens)
http://login.ring0.localtest.me:8880/resources/...  → keycloak-service:8080   (CSS, JS, images of the login page)
http://login.ring0.localtest.me:8880/admin/...      → 404 – not routed
http://admin.ring0.localtest.me:8880/...            → keycloak-service:8080   (admin console, Admin API)
```

| Keycloak setting (in `values-ring0.yaml`) | Why |
|---|---|
| `hostname: http://login.ring0.localtest.me:8880` | Every link, redirect and the token issuer (`iss`) use the public URL – not the pod name or `localhost` |
| `admin: http://admin.ring0.localtest.me:8880` | The admin console lives on its own hostname (so the gateway can keep `/admin` off the public one) |
| `strict: true` | Keycloak ignores the request's Host header – a forged Host can't change the issuer |
| `backchannelDynamic: true` | Pods inside the cluster (later: the BFF) can still call Keycloak via `keycloak-service` |
| `proxyHeaders: xforwarded` | Trust `X-Forwarded-*` from Envoy (client IP in events/brute-force detection, original protocol) |

### Files
```
charts/keycloak-ring/templates/httproutes.yaml   NEW – login route (/realms/, /resources/) + admin route (/)
charts/keycloak-ring/templates/keycloak.yaml     hostname.admin, backchannelDynamic, proxy.headers
charts/keycloak-ring/values.yaml                 defaults (empty = no route, request host)
charts/keycloak-ring/values-ring0.yaml           ring0 hostnames, strict, xforwarded, route hosts
```

### Steps
1. Check the chart renders (expect `Cluster`, `Keycloak`, 2 × `HTTPRoute`):
   ```
   helm template ring0 charts/keycloak-ring -f charts/keycloak-ring/values-ring0.yaml | grep -E "^kind:|hostname|admin:|headers:"
   ```
2. Push:
   ```
   git add charts platform && git commit -m "Phase 3b/3c: Keycloak routes + public hostnames" && git push
   argocd app get root --refresh && argocd app get ring0
   ```
3. Watch the rolling update (hostname options changed → operator rolls the pods):
   ```
   kubectl -n ring0 get pods -w                       # keycloak-1 replaced, then keycloak-0 (Ctrl+C)
   kubectl -n ring0 get keycloak keycloak -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.message}{"\n"}{end}'
   kubectl -n ring0 get httproute                     # keycloak-login, keycloak-admin
   ```
4. Test without the browser:
   ```
   # public: discovery document – issuer must be the public URL
   curl -s http://login.ring0.localtest.me:8880/realms/master/.well-known/openid-configuration | jq -r .issuer
   #   → http://login.ring0.localtest.me:8880/realms/master
   # /admin on the public hostname is refused
   curl -s -o /dev/null -w "%{http_code}\n" http://login.ring0.localtest.me:8880/admin/      # → 404
   # admin hostname serves the console
   curl -s -o /dev/null -w "%{http_code}\n" http://admin.ring0.localtest.me:8880/admin/      # → 200 or 302
   ```
5. Browser (private window):
   - **http://admin.ring0.localtest.me:8880/admin** (redirects to `/admin/master/console/`) → log in with the ring0 admin
   - **http://login.ring0.localtest.me:8880/realms/master/account** → the KC Platform login page on the public hostname
   - The port-forward on `localhost:8095` is no longer needed (and now redirects to the public hostnames)

### Troubleshooting (3b/3c)
| Symptom | Check |
|---|---|
| `helm template` error | Paste it – usually indentation in values |
| Pods restart repeatedly after the push | `kubectl -n ring0 logs keycloak-0 --tail 40` – a hostname option typo stops startup |
| `curl` → 404 on `/realms/...` | Route not attached: `kubectl -n ring0 describe httproute keycloak-login` → Accepted / ResolvedRefs |
| `curl` → 503 | Route attached but no healthy backend: service name/port – `kubectl -n ring0 get svc keycloak-service` |
| Issuer shows `localhost` or a pod name | `hostname` not applied – check the Keycloak resource: `kubectl -n ring0 get keycloak keycloak -o yaml \| grep -A6 hostname` |
| Admin console spins / "Invalid redirect" | Open it on the **admin** hostname, not the login one; clear cookies for `localtest.me` |

## 3d – Admin/engine split

```
admin.ring0.localtest.me:8880 ──► keycloak-admin-service  ──► keycloak-admin-0              (1 pod)
login.ring0.localtest.me:8880 ──► keycloak-engine-service ──► keycloak-engine-0, -1        (2 pods)
                                   all 3 pods: same image, same database kc-db, ONE cache cluster
```
- **Customers never reach the admin pod**; heavy admin work can't slow down logins; each group scales on its own.
- **Config changes made on the admin pod are live on the engines at once:** written to the shared database, and the
  cache cluster tells every pod to drop its stale copy.
- It is a split of **traffic and compute**, not of configuration or versions – both groups always run the same image.

### Two details that make it work
| Detail | Why |
|---|---|
| **One cache cluster across two Keycloak resources** | Pods find each other through the shared database (Keycloak 26's default discovery, `jdbc-ping`), so admin and engine pods join the same cluster |
| **Own NetworkPolicy** (`templates/networkpolicy.yaml`), operator's policy off | The operator's built-in policy only lets pods of the *same* Keycloak resource use the cluster ports 7800/57800 – admin and engine would end up in two separate caches. Ours allows all Keycloak pods of the ring on 7800/57800, the gateway on 8080, and anyone on 9000 (health) |

### Files
```
charts/keycloak-ring/templates/keycloak.yaml        one Keycloak resource per group (admin, engine)
charts/keycloak-ring/templates/networkpolicy.yaml   NEW – ring-wide policy (cluster ports between all Keycloak pods)
charts/keycloak-ring/templates/httproutes.yaml      login → keycloak-engine-service, admin → keycloak-admin-service
charts/keycloak-ring/values.yaml                    keycloak.groups.admin / .engine, networkPolicy: true
charts/keycloak-ring/values-ring0.yaml              ring0: admin 1 pod, engine 2 pods
```

### Steps
0. **Create a permanent admin user first** (important). The old Keycloak resource `keycloak` disappears, and with it
   the secret `keycloak-initial-admin`. The new resources get new `…-initial-admin` secrets, but their random
   passwords are **not** applied – the master realm already has an admin – so they won't work.
   In the admin console (http://admin.ring0.localtest.me:8880/admin): **master → Users → Add user** `kcadmin` →
   **Credentials → Set password** (Temporary OFF) → **Role mapping → Assign role → Filter by realm roles → `admin`**.
   Log out, log in as `kcadmin` to check. Save the password in your password manager.
1. Check the chart renders – expect `Cluster`, 2 × `Keycloak`, `NetworkPolicy`, 2 × `HTTPRoute`:
   ```
   helm template ring0 charts/keycloak-ring -f charts/keycloak-ring/values-ring0.yaml | grep -E "^kind:|^  name:"
   ```
2. Push:
   ```
   git add charts platform README.md && git commit -m "Phase 3d: admin/engine split + ring NetworkPolicy" && git push
   ```
3. Watch the switch (2–4 minutes; ring0 is briefly unavailable – the old pods go, the new ones start):
   ```
   kubectl -n ring0 get pods -w          # keycloak-0/-1 go; keycloak-admin-0, keycloak-engine-0/-1 come (Ctrl+C)
   kubectl -n ring0 get keycloak         # keycloak-admin, keycloak-engine
   ```
4. Verify:
   ```
   # ONE cache cluster with 3 members (admin + 2 engines)
   kubectl -n ring0 logs keycloak-engine-0 | grep "cluster view" | tail -1
   # only our policy remains
   kubectl -n ring0 get networkpolicy
   # routes go to the right group
   kubectl -n ring0 get httproute keycloak-login -o jsonpath='{.spec.rules[0].backendRefs[0].name}'; echo   # keycloak-engine-service
   kubectl -n ring0 get httproute keycloak-admin -o jsonpath='{.spec.rules[1].backendRefs[0].name}'; echo   # keycloak-admin-service
   curl -s http://login.ring0.localtest.me:8880/realms/master/.well-known/openid-configuration | jq -r .issuer
   curl -sI http://admin.ring0.localtest.me:8880/admin | grep -iE "^HTTP|^location"
   ```
5. **Propagation test** – change on the admin pod, see it on the engines straight away:
   - Admin console → **Create realm** `demo3d`
   - `curl -s -o /dev/null -w "%{http_code}\n" http://login.ring0.localtest.me:8880/realms/demo3d/.well-known/openid-configuration` → **200**
     (served by an engine pod that never received the request that created the realm)

### Troubleshooting (3d)
| Symptom | Check |
|---|---|
| Cluster view shows `(1)` or `(2)` members | Pods can't reach each other on 7800: `kubectl -n ring0 get networkpolicy` (only `keycloak-ring`?); `kubectl -n ring0 logs keycloak-admin-0 \| grep -iE "jgrp\|ispn"` |
| Can't log in to the admin console | Use the permanent user from step 0 (the old `keycloak-initial-admin` secret is gone) |
| 503 on a hostname | Service names: `kubectl -n ring0 get svc` → `keycloak-admin-service`, `keycloak-engine-service` |
| Engine doesn't see a new realm | Same as the first row – separate caches; also check both use the same DB: `kubectl -n ring0 get keycloak -o yaml \| grep host:` |
