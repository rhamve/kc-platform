# Phase 4 – Realm configuration as code

Realms live in Git. **keycloak-config-cli** makes Keycloak match these files – through the **admin pod's**
Admin REST API – every time Argo CD syncs ring0. No more clicking in the admin console for realm setup.

```
realms/*.yaml (Git) ──► ConfigMap keycloak-realm-config ──► Job keycloak-config (PostSync hook)
                                                             │ client_credentials as "config-cli"
                                                             ▼
                                   keycloak-admin-service:8080 /admin/realms/...  (Admin REST API)
                                                             │ shared DB + cache
                                                             ▼
                                   keycloak-engine pods serve the new config at once
```

## Files
```
charts/keycloak-ring/realms/demo3d.yaml                 the realm: theme, brute force, roles, client demo-spa, user alice
charts/keycloak-ring/templates/configcli-configmap.yaml  realms/*.yaml → ConfigMap
charts/keycloak-ring/templates/configcli-job.yaml        the Job (Argo CD PostSync hook)
charts/keycloak-ring/values.yaml                         configCli: image, client, secret (off by default)
charts/keycloak-ring/values-ring0.yaml                   configCli.enabled: true
```

## Step 0 – a service account for keycloak-config-cli (once, by hand)
A machine identity, not your personal admin login. In the admin console (http://admin.ring0.localtest.me:8880/admin),
realm **master**:
1. **Clients → Create client** → Client ID `config-cli` → Next
2. **Client authentication ON**, **Service accounts roles ON**; untick Standard flow and Direct access grants → Next → Save
3. **Service accounts roles** tab → **Assign role** → **Filter by realm roles** → `admin` → Assign
4. **Credentials** tab → copy the **Client secret**

Then store the secrets in Kubernetes (never in Git):
```
kubectl -n ring0 create secret generic kc-config-cli \
  --from-literal=client-secret='<paste the client secret>' \
  --from-literal=demo-alice-password='<choose a password for alice>'
```

## Steps
1. Check the chart renders – expect a `ConfigMap keycloak-realm-config` and a `Job keycloak-config` in addition:
   ```
   helm template ring0 charts/keycloak-ring -f charts/keycloak-ring/values-ring0.yaml | grep -E "^kind:|^  name:"
   ```
2. Push:
   ```
   git add charts config README.md && git commit -m "Phase 4: realm config as code (keycloak-config-cli)" && git push
   ```
3. Watch the Job (runs after the sync, takes ~30–60 s):
   ```
   kubectl -n ring0 get jobs -w                     # keycloak-config → COMPLETIONS 1/1 (Ctrl+C)
   kubectl -n ring0 logs job/keycloak-config | tail -20
   ```
4. Check the result:
   - Admin console → realm **demo3d**: display name "Demo 3D", client `demo-spa`, user `alice` with roles `app-user`, `app-admin`
   - `curl -s http://login.ring0.localtest.me:8880/realms/demo3d | jq .realm` → `"demo3d"`
   - Log in as alice: http://login.ring0.localtest.me:8880/realms/demo3d/account → the KC Platform login page

## Try GitOps for realms
| Experiment | Do | Expect |
|---|---|---|
| Change via Git | `displayName: Demo 3D (from Git)` → push | Job runs again; the new name shows in the account console |
| Add a client | Copy the `demo-spa` block as `demo-spa2` → push | Client appears |
| Remove what Git added | Delete the `demo-spa2` block → push | keycloak-config-cli deletes it again (it only deletes what it created) |
| Drift | Rename the realm's display name in the console | Stays until the next sync – then Git wins. (Argo CD can't see inside Keycloak; the Job runs on syncs) |

## Troubleshooting
| Symptom | Check |
|---|---|
| Job pod `CreateContainerConfigError` | Secret `kc-config-cli` missing or a key misspelt: `kubectl -n ring0 describe pod -l app.kubernetes.io/name=keycloak-config-cli` |
| Log: `401 Unauthorized` / `invalid_client` | Client secret wrong, or `config-cli` isn't confidential with service accounts on |
| Log: `403 Forbidden` | The service account lacks the realm role `admin` (Service accounts roles tab) |
| Log: `404` on `/admin/realms` | The admin API may only answer on the admin hostname – paste the log; we'd switch `KEYCLOAK_URL` |
| Pod `ImagePullBackOff` / `exec format error` | Image tag or architecture: `kubectl -n ring0 describe pod …` → Events |
| Job never appears | It's a PostSync hook: it runs only when Argo CD syncs ring0 (`argocd app sync ring0` forces one) |
