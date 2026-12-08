# RUNBOOK: Networking and Cloud Infrastructure (Team 6)

How to **operate**, **check**, and **recover** the Statustracker app on our k3d cluster.
For the full first-time setup, see "How to Run This Project" in the top-level `README.md`.
For our full command history and drill results, see `NOTES.md`.

## Quick Reference

| Item | Value |
|---|---|
| VM | `caps-inet4031-dev-app-02.oit.umn.edu` (Shared VM, RHEL, no `sudo`) |
| Cluster | `team6`: `k3d-team6-server-0`, `k3d-team6-agent-0`, `k3d-team6-agent-1`, plus `k3d-team6-serverlb` |
| App URL | `http://localhost:8096` (`/health`, `/incidents`) |
| Prometheus | port-forward to `9096` |
| Flask | 2 to 4 pods (HPA, 50% CPU target) |
| nginx | 3 pods, one per node (topology spread), `externalTrafficPolicy: Local` |
| Database | 1 Postgres pod (not scaled) |
| Memory budget | 768Mi extra beyond baseline; Flask and nginx have memory requests and limits |

---

## 1. Operate

### Start of every session

```bash
ssh <x500>@caps-inet4031-dev-app-02.oit.umn.edu
cd ~/inet4031-team6
export KUBECONFIG=~/.config/k3d/kubeconfig-team6.yaml
export N=6
git switch main && git pull
```

### Deploy or update the app

```bash
kubectl apply --dry-run=server -f manifests/   # check first
kubectl apply -f manifests/
kubectl rollout status deployment/nginx --timeout=120s
kubectl rollout status deployment/flask --timeout=120s
```

### Change the nginx config

The config lives in the `nginx-cm0` ConfigMap. nginx only reads it on start, so restart after applying:

```bash
kubectl apply -f manifests/nginx-cm0-configmap.yaml
kubectl rollout restart deployment/nginx
kubectl rollout status deployment/nginx --timeout=120s
```

### Run the load tests

```bash
k6 run capstone/networking-cloud/k6/baseline.js      # normal traffic, 5 users, 2 min
k6 run load-test.js                                  # heavy traffic for autoscaling
kubectl get hpa -w                                   # watch Flask scale (second terminal)
```

### Run the node-failure drill

Full steps and results are in `NOTES.md` (Criterion 2). Short version, in one terminal:

```bash
E=capstone/networking-cloud/evidence
k6 run -q --no-color capstone/networking-cloud/k6/drill.js > $E/drill-k6.txt 2>&1 & K6_PID=$!
# about 30 seconds later:
echo "STOP agent-0: $(date)" > $E/drill-times.txt; docker stop k3d-team6-agent-0
sleep 190
echo "START agent-0: $(date)" >> $E/drill-times.txt; docker start k3d-team6-agent-0
wait $K6_PID
grep http_req_failed $E/drill-k6.txt
```

Only stop `k3d-team6-agent-0` or `k3d-team6-agent-1`. Never stop the server or the load balancer. Always start the node again.

### Save evidence

```bash
<command> | tee capstone/networking-cloud/evidence/<name>.txt
```

Commit evidence on a branch and merge by PR. Never push to `main` directly.

---

## 2. Check (is it healthy?)

Run the Environment Checkpoint:

```bash
k3d cluster list
kubectl get nodes -o wide
kubectl get deploy,svc,pods -n default -o wide
kubectl get hpa,pdb,networkpolicy -n default
kubectl get pods -n monitoring
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8096/health
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8096/incidents
kubectl top nodes
docker ps --filter name=k3d-team6-
```

**Healthy looks like:**

| Check | Expected |
|---|---|
| Nodes | 3 nodes, all `Ready` |
| Pods | All `Running` and `1/1`; 3 nginx pods on 3 different nodes |
| HPA | Shows a CPU %, not `<unknown>`; Flask between 2 and 4 |
| NetworkPolicies | `default-deny-ingress` plus the allow rules |
| Health checks | Both `curl` commands print `200` |
| Containers | server-0, agent-0, agent-1 and serverlb all `Up` |

Normal performance (baseline, Nov 19): 0% failed, about 52 ms average, 68 ms P95.

---

## 3. Recover

| Problem | What you see | Fix |
|---|---|---|
| kubectl can't reach the cluster | `connection refused` or `current-context is not set` | `export KUBECONFIG=~/.config/k3d/kubeconfig-team6.yaml` (resets every login) |
| A node is down | Node `NotReady`; `docker ps` doesn't show it as `Up` | `docker start k3d-team6-agent-0` (or `agent-1`), then wait about 1 min and run `kubectl get nodes` |
| Flask image missing | Pod stuck in `ErrImagePull` or `ImagePullBackOff` | `k3d image import week-2-flask:latest -c team6`, then `kubectl delete pod <pod-name>` so it restarts |
| A pod won't start | `CrashLoopBackOff` or `Pending` | `kubectl describe pod <pod-name>` and `kubectl logs <pod-name>`; `Pending` usually means not enough memory or no node fits the spread rule |
| App returns errors | `curl` gives `502` or `504` | `kubectl get pods -o wide` to find the pod that isn't Ready; check `kubectl logs` for nginx and Flask |
| HPA shows `<unknown>` | No CPU number | `kubectl describe hpa flask`; check `kubectl top pods` works (metrics-server). Tell the TA if it doesn't |
| nginx config change not working | Old behavior after applying | `kubectl rollout restart deployment/nginx` |
| Bad change merged | App broke after an apply | Revert the PR on GitHub, `git pull`, then `kubectl apply -f manifests/` |
| Cluster itself is broken | Server container `Exited`, nothing responds | Tell the team and the TA. Do not delete a shared cluster on your own |
| Full rebuild | Fresh VM or deleted cluster | Follow "How to Run This Project" in `README.md` (cluster create with `--agents 2`, image import, `kubectl apply -f manifests/`), then run the Check section above. Log anything that breaks in `REBUILD-GAPS.md` |

### Delete the environment (end of demo)

```bash
k3d cluster delete team6
k3d cluster list     # should no longer show team6
```

The repo and evidence files stay on disk.

---

## Rules for the Shared VM

- No `sudo` and no `tofu` commands.
- Only stop our own agent containers. Never stop the server or the load balancer.
- Debug pods need a memory limit of 64Mi or less, and must be deleted afterward.
- Run port-forwards in the foreground. Clean up with `pkill -u $USER -f "kubectl port-forward"`.
