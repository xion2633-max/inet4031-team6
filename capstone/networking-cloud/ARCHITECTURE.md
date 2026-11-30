# Statustracker Architecture
## 1. Overview

Statustracker is the incident-tracking web app used by Harborlight Logistics' Operations Support Desk. It runs in the `default` namespace of our team's k3d Kubernetes cluster (a server node plus agent nodes, all as Docker containers on the shared VM). Prometheus runs in the `monitoring` namespace.

Three tiers handle each request:

- **Nginx** receives HTTP traffic on port 80 and proxies it to Flask.
- **Flask** runs the application logic on port 5000 and talks to the database.
- **Database (PostgreSQL)** stores incident data on port 5432.

## 2. Diagram

```mermaid
flowchart LR
  K6["k6 on VM<br/>localhost:8096"] --> LB["k3d load balancer<br/>container:k3d-team6-serverlb"]
  LB --> NXS["Service nginx<br/>LoadBalancer :80"]
  NXS --> NX["Nginx pod<br/>10.42.0.100:80"]
  NX --> FLS["Service flask<br/>ClusterIP 10.43.37.32:5000"]
  FLS --> FL["Flask pod(s)<br/>10.42.0.97:5000"]
  FL --> DBS["Service db<br/>ClusterIP 10.43.244.169:5432"]
  DBS --> DB[("DB pod<br/>10.42.0.101:5432")]

  subgraph MON["monitoring namespace"]
    PROM["prometheus-server pod"]
  end
  PROM -. "scrape :5000<br/>allow-prometheus-to-flask" .-> FL

  HPA["HPA (TODO: add once deployed)"] -.-> FL
  PDB["PDBs (TODO: add once deployed)"] -.-> FL
```

Pod IPs are from `kubectl get endpoints -n default` and change when pods are rescheduled.

## 3. Request trace

One request from the k6 client to the database. Every object below was found with a command, listed in the last column.

| Hop | Object | DNS name / address | NetworkPolicy allowing it | How I found it |
|---|---|---|---|---|
| k6 client on the VM | `http://localhost:8096` | n/a | none (outside the cluster) | k6 script in `capstone/networking-cloud/k6/` |
| k3d load balancer | container `k3d-team6-serverlb` | node IPs `100.97.6.2`, `.3`, `.4` | none | `docker ps --filter name=k3d-<cluster>-`; `kubectl get svc` (EXTERNAL-IP column) |
| Nginx | Service `nginx` (LoadBalancer, `80:31423`) to pod `10.42.0.100:80` | `nginx.default.svc.cluster.local` = `10.43.190.186` | `allow-ingress-to-nginx` (any source, port 80/TCP) | `kubectl get svc,endpoints -n default` |
| Nginx to Flask | Service `flask` (ClusterIP, `5000/TCP`) to pod `10.42.0.97:5000` | `flask.default.svc.cluster.local` = `10.43.37.32` | `allow-nginx-to-flask` (from `app=nginx`, port 5000/TCP) | `kubectl get svc,endpoints -n default`; `kubectl get networkpolicy -o yaml` |
| Flask to database | Service `db` (ClusterIP, `5432/TCP`) to pod `10.42.0.101:5432` | `db.default.svc.cluster.local` = `10.43.244.169` | `allow-flask-to-postgres` (from `app=flask`, port 5432/TCP) | `kubectl get svc,endpoints -n default`; `kubectl get networkpolicy -o yaml` |
| Side path (not on the k6 path) | `prometheus-server` pod to Flask | n/a | `allow-prometheus-to-flask` (tightened, see section 5) | `kubectl get networkpolicy -o yaml` |

Also in place: `default-deny-ingress` (selects every pod in `default`), so any pod without an explicit allow rule receives no inbound traffic.

How Nginx finds Flask: the Nginx config listens on port 80 and uses `proxy_pass http://flask:5000;`. The short name `flask` resolves through cluster DNS to the `flask` Service (`flask.default.svc.cluster.local`, ClusterIP 10.43.37.32), because the Nginx pod is in the `default` namespace. kube-proxy then forwards to a Flask pod endpoint.

## 4. Service discovery

When a pod connects to `flask.default.svc.cluster.local`:

1. The pod's resolver asks CoreDNS (the cluster DNS service).
2. CoreDNS returns the Service's ClusterIP, `10.43.37.32`. Our test output confirms this: a failed connection from `dns-debug` reported `10.43.37.32` as the target.
3. The packet goes to the ClusterIP. kube-proxy rules on the node forward it to one of the Service's endpoints, today the single pod at `10.42.0.97:5000`.
4. Ingress NetworkPolicies are evaluated at the destination pod.

Server:         10.43.0.10
Address:        10.43.0.10:53

Name:   flask.default.svc.cluster.local
Address: 10.43.37.32


Server:         10.43.0.10
Address:        10.43.0.10:53

Name:   db.default.svc.cluster.local
Pending: add the `kubectl get endpoints flask` output once the HPA has scaled Flask.


NAME                     READY   STATUS    RESTARTS          AGE   IP            NODE                NOMINATED NODE   READINESS GATES
db-78bcbc9bd4-5mwn4      1/1     Running   2 (6d10h ago)     17d   10.42.0.101   k3d-team6-agent-0   <none>           <none>
flask-568ccc9777-s9m7d   1/1     Running   4                 17d   10.42.0.97    k3d-team6-agent-0   <none>           <none>
nginx-6745b77df6-gt5h4   1/1     Running   149 (6d10h ago)   44d   10.42.0.100   k3d-team6-agent-0   <none>           <none>
All five NetworkPolicies are ingress-only. There is no egress policy, so DNS lookups are not restricted.

## 5. NetworkPolicy change

**Policy:** `allow-prometheus-to-flask` (namespace `default`, selects `app=flask`, port 5000/TCP). Source file: `manifests/allow-prometheus-to-flask.yaml`.

**Before:** the policy allowed ingress from any pod in the `monitoring` namespace. A test pod (`dns-debug`) in `monitoring` reached `http://flask.default.svc.cluster.local:5000/health` and got `{"status":"ok"}`.

**Change:** the `from:` entry now combines a `namespaceSelector` (`monitoring`) and a `podSelector` (`app.kubernetes.io/name=prometheus`, `app.kubernetes.io/component=server`) in a single list item, which means AND. Only the Prometheus server pod in `monitoring` can reach Flask.

**After:** `dns-debug` is refused (`Connection refused`, exit 1). The Prometheus server pod still gets `{"status":"ok"}`, so scraping is unaffected.

| Client | Before | After |
|---|---|---|
| `dns-debug` (namespace `monitoring`) | allowed, exit 0 | refused, exit 1 |
| `prometheus-server` pod | allowed, exit 0 | allowed, exit 0 |

**Evidence:** `capstone/networking-cloud/evidence/netpol-before-after.txt` (BEFORE 05:34 CST, AFTER 05:36 CST, Nov 30 2026).

**Limits of this test:** it covers the `monitoring` to Flask path only. `allow-nginx-to-flask` and `allow-flask-to-postgres` were already limited to specific pod labels and ports and were not changed. `allow-ingress-to-nginx` has no `from:` rule, so any source can reach Nginx on port 80. That is intentional for the entry point.

**Scrape check:** after the change, the Prometheus targets API shows the Flask endpoint `http://10.42.0.97:5000/metrics` as `up`, last scraped at 12:06:34 UTC (about 30 minutes after the 11:36 UTC policy change). Evidence: `evidence/prometheus-scrape-after.txt`.

## 6. Scaling and availability


- **(baseline):** `nginx`, `flask`, and `db` each run one replica, and all three run on node `k3d-team6-agent-0` (see `evidence/pod-placement-baseline.txt`). `k3d-team6-agent-1` runs none of the app pods. At this baseline, losing `agent-0` takes down every tier, and stopping `agent-1` affects nothing. The node-failure drill therefore requires spreading the Flask and Nginx replicas across both agents first, and stopping the agent that does not host the database.

- **Pending:** pod placement, HPA, PodDisruptionBudgets, memory budget and node-failure drill results will be added here once their evidence files exist.
