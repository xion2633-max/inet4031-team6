# INET 4031: Team 6 Repository

This is the semester-long repository for our team's INET 4031 Systems Administration
project: an incident-tracking application built and operated across nine weeks,
moving from Docker Compose through Kubernetes, Infrastructure as Code, CI/CD,
observability, security hardening, and backup/recovery.

**The full in-depth lab instructions for every week are in the "Wiki" tab of each week's lab repository.**

## Team

**Team Name:** Scrum Team 6

**Team Number:** 6

**Roster:**

| Name |
|------|
| Passion Xiong |
| Milka D Tessema|
| Ayden v Chhunn|
| Trisha Xiong |
| Saad Ali |

See `team-charter.md` for role assignments and the 7-sprint rotation schedule.

## Directory Structure

```
README.md              - this file
team-charter.md         - team roles, rotation schedule, operating agreements
ansible/                - playbook that grows one role per week (Weeks 1-4)
scripts/                - validation check scripts, one per week
docs/                   - sprint retrospectives, environment log, acceptance criteria, QA reports
week-1/ .. week-9/      - per-week working directories (some weeks' real deliverables
                          live in top-level dirs instead - manifests/, infrastructure/,
                          .github/workflows/ - see each week-N README for specifics)
```

## Getting Each Week's Starter Content

Starting Week 2, each week has a corresponding `inet4031-week0N` repo with starter
and reference files for that week. You pull only what you need from it into this one
repo, it will never replace this repository.

## Team Documents

**Google Doc:** https://docs.google.com/document/d/1J4TtaxulsHYQAvP6ec-7hOidk5_1yIrxYDrR5t0MFgM/edit?tab=t.0 

All sprint reflections, screenshots, and storage-check output are recorded in this
document as each week's wiki directions require.

**Project Board:** https://github.com/users/xion2633-max/projects/1/views/1

## Getting Started

1. Read the Week 1 wiki directions completely before beginning.
2. Follow Part 1, then Part 2, then Part 3 in order.
3. Before submitting, run `./scripts/check-week1.sh` from the repo root to verify
   all Week 1 requirements are met.
4. Reference `docs/qa-report-1.md` for the sign-off checklist.

## Questions or Issues

1. Check the troubleshooting notes in the wiki.
2. Consult with your team's System Admin and QA roles.
3. Contact the course instructor if blocked.

# Environment Checkpoint

```
export N=6
k3d cluster list
kubectl get nodes -o wide
kubectl get deploy,svc,pods -n default
kubectl get networkpolicy -n default
kubectl get pods -n monitoring
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:$((8090 + N))/health
kubectl top nodes
```

# How to Run This Project

## 1. Clone the Repository

```
git clone https://github.com/xion2633-max/inet4031-team6.git
cd inet4031-team6
```

## 2. Verify the Environment

Ensure the required tools are installed:

```
docker --version
kubectl version --client
k3d version
k6 version
```

Verify Docker is running:

```
docker info
```

## 3. Create the Kubernetes Cluster

Create a new k3d cluster with the required port mapping.

```
k3d cluster create team6 --agents 2 \
  --subnet 100.97.6.0/24 \
  -p "8096:80@loadbalancer" \
  --k3s-arg "--disable=traefik@server:0"
```

Verify the cluster:

```
k3d cluster list
kubectl config current-con
kubectl get nodes -o wide
```

Verify the port mapping:

```
docker ps
```

The `k3d-team6-serverlb` container should show port `8096` mapped to port `80`.

Wait for Kubernetes system pods to become ready:

```
kubectl get pods -n kube-system
```

## 4. Build and Import the Flask Docker Image

The Flask application uses a custom Docker image named `week-2-flask:latest`.

Build the image from the project root:

```
docker build -t week-2-flask:latest ./week-2/app
```

Verify the image:

```
docker images | grep week-2-flask
```

Import the image into the k3d cluster:

```
k3d image import week-2-flask:latest -c team6
```

This makes the locally built Flask image available to Kubernetes without requiring it to be downloaded from a remote registry.

## 5. Install Prometheus
```
helm version

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus-community/prometheus --version 29.35.0

kubectl create namespace monitoring

helm install prometheus prometheus-community/prometheus \
  --version 29.35.0 \
  --namespace monitoring \
  -f week-5/prometheus-values.yaml
```

The install takes one to two minutes. Wait for the pods:

```
kubectl get pods -n monitoring --watch      # Ctrl+C once stable
```

## 6. Deploy Kubernetes Manifests

Apply the Kubernetes manifests from the `manifests/` directory:

```
kubectl apply -f manifests/

kubectl patch deployment flask \
  --type strategic \
  --patch-file manifests/flask-securitycon-patch.yaml
```

This directory contains the application's Kubernetes resources, including:

- PostgreSQL deployment and service.
- Database persistent volume claim.
- Flask deployment and service.
- Flask secrets and service account.
- Nginx deployment, service, and ConfigMap.
- Horizontal Pod Autoscaler.
- Network policies.
- Role-based access control resources.

**Note:** If `flask-securitycon-patch.yaml` is a patch fragment rather than a standalone Kubernetes resource, it must be applied through its intended patch mechanism instead of included in the directory-wide apply command.

## 7. Verify Deployments

Check the application deployments:

```
kubectl get deployments
```

Check the pods:

```
kubectl get pods -o wide
```

Check persistent storage:

```
kubectl get pvc
```

Check autoscaling:

```
kubectl get hpa
```

If a deployment does not become ready, inspect its pods and events:

```
kubectl describe pods
kubectl get events --sort-by=.metadata.creationTimestamp
```

## 8. Verify Application Health

Test the Flask health endpoint through the Nginx reverse proxy:

```
curl -i http://localhost:8096/health
```

**Expected response:**

```
HTTP/1.1 200 OK
```

If the health check fails, inspect the application logs:

```
kubectl logs deployment/flask
kubectl logs deployment/nginx
kubectl logs deployment/db
```

Environment Checkpoint:

```
export N=6
k3d cluster list
kubectl get nodes -o wide
kubectl get deploy,svc,pods -n default
kubectl get networkpolicy -n default
kubectl get pods -n monitoring
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:$((8090 + N))/health
kubectl top nodes     # can take about a minute to work on a fresh cluster
```

## 9. Run Load Tests

The project includes k6 tests for measuring baseline performance and demonstrating Kubernetes autoscaling.

### 9.1 Baseline Test

Run the baseline test to measure application performance under normal traffic and save the baseline test output in the evidence directory:

```
k6 run capstone/networking-cloud/k6/baseline.js \
  | tee capstone/networking-cloud/evidence/baseline-test.txt
```

Save one baseline snapshot of replicas and memory, taken before any load test:

```
{ kubectl get deploy; kubectl top pods -A; kubectl top nodes; free -h; } \
  | tee capstone/networking-cloud/evidence/baseline-resources.txt
```

### 9.2 Autoscaling Test

Terminal 1, watch the HPA:

```
kubectl get hpa -w | tee capstone/networking-cloud/evidence/hpa-over-time.txt
```

Terminal 2, watch the pods:

```
kubectl get pods -o wide -w | tee capstone/networking-cloud/evidence/pod-scaling.txt
```

Terminal 3, run the load:

```
k6 run capstone/networking-cloud/k6/load-test.js \
  | tee capstone/networking-cloud/evidence/autoscaling-test.txt
```

Monitor CPU and memory utilization:

```
kubectl top pods
kubectl top nodes
```

The Flask deployment should scale between 2 and 4 replicas based on CPU utilization, as configured in `flask-hpa.yaml`.

After the test, verify the final replica count:

```
kubectl get deployment flask \
  | tee capstone/networking-cloud/evidence/final-flask-replicas.txt

kubectl get hpa \
  | tee -a capstone/networking-cloud/evidence/final-flask-replicas.txt
```

## 10. Run the Node Failure Drill

Safety first. Every container name must start with k3d-team6-:

```
docker ps --filter name=k3d-team6-
kubectl get pods -o wide
```

Run the node failure drill, terminal 1, watch nodes:

```
kubectl get nodes -w | tee capstone/networking-cloud/evidence/node-status.txt
```

Terminal 2, watch pods:

```
kubectl get pods -o wide -w | tee capstone/networking-cloud/evidence/pod-recovery.txt
```

Terminal 3, run the drill traffic:

```
k6 run capstone/networking-cloud/k6/drill.js \
  | tee capstone/networking-cloud/evidence/node-failure-drill.txt
```

Terminal 4, stop and restart one agent while k6 runs, recording both times:
```
# 1 minute into k6
echo "STOP  $(date -Is)  k3d-team6-agent-0" | tee -a capstone/networking-cloud/evidence/drill-times.txt
docker stop k3d-team6-agent-0

# wait at least 3 minutes while k6 is still running

echo "START $(date -Is)  k3d-team6-agent-0" | tee -a capstone/networking-cloud/evidence/drill-times.txt
docker start k3d-team6-agent-0
```

Watch terminal one until k3d-team6-agent-0 is ready.

When k6 finishes and the node is Ready again, press Ctrl+C in terminals 1 and 2. Do not press Ctrl+C in terminal 3 before k6 ends, or the summary is cut short.

PodDisruptionBudget evidence:
```
kubectl get pdb | tee capstone/networking-cloud/evidence/pdb.txt
kubectl describe pdb | tee -a capstone/networking-cloud/evidence/pdb.txt
```

## 11. Save Evidence

Save test results and supporting evidence in:

```
capstone/networking-cloud/evidence/
```

Evidence should include:

- Baseline load-test results.
- Autoscaling test results.
- HPA scaling history.
- Pod replica counts before, during, and after testing.
- Node failure and recovery timestamps.
- Application health-check results.
- Memory calculations and resource utilization.
- Relevant Kubernetes command outputs.

To review the collected evidence files:

```
ls -lh capstone/networking-cloud/evidence/
```

**Important:** The `tee` command overwrites an existing file by default. Use `tee -a` when you want to append additional results instead.

## 12. Additional Documentation

The following files provide additional project information:

- `capstone/networking-cloud/ARCHITECTURE.md` – Application networking and architecture.
- `capstone/networking-cloud/TOOL-VERSIONS.txt` – Installed tool versions.
- `capstone/networking-cloud/REBUILD-GAPS.md` – Fresh VM rebuild issues.
- `capstone/networking-cloud/NOTES.md` – Additional project notes.

## 13. Cleanup

When finished testing, delete the k3d cluster:

```
k3d cluster delete team6
```

Verify that it has been removed:

```
k3d cluster list
```

The repository and its evidence files remain on disk.
