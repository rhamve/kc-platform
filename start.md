1. Start everything
# open Docker Desktop first, wait until it says "running"
cd ~/Documents/arutperumjothi/learn/kc-platform
git pull && git status                                    # should be clean
docker start kc-lab-control-plane kc-lab-worker kc-lab-worker2
kubectl config use-context kind-kc-lab
kubectl wait --for=condition=Ready nodes --all --timeout=180s
kubectl -n argocd get applications                        # wait until all Synced / Healthy (2–4 min)


2. Check that it's all back
kubectl -n ring0 get cluster,keycloak,pods                # kc-db-1, keycloak-0, keycloak-1 Running
kubectl -n envoy-gateway-system get pods                  # envoy-gateway + envoy-…-platform-gw Running
curl -sI http://argocd.localtest.me:8880 | head -1        # HTTP/1.1 200 OK
argocd login --username admin                             # the CLI session has expired


# Login to Keycloak Admin Console 

kubectl -n ring0 get secret keycloak-initial-admin -o jsonpath='{.data.username}' | base64 -d; echo
kubectl -n ring0 get secret keycloak-initial-admin -o jsonpath='{.data.password}' | base64 -d; echo
## URL
URL 
http://admin.ring0.localtest.me:8880/admin

FULL URL 
http://admin.ring0.localtest.me:8880/admin/master/console/
