# Rebuild Gap Log: Networking and Cloud Infrastructure (Team 6)

Gaps found while rebuilding the environment from the repo, from the Week 13 dry run through the Week 14 live demo. Each gap was fixed by pull request or documented in the README.

Rebuild dates: 2026-12-03 (Week 13 dry run attempt), 2026-12-09 (practice rebuilds), 2026-12-10 (Week 14 live demo rebuild)
VM: Shared VM (Dec 3 attempt), replacement VM (Dec 9 and Dec 10)
Started from commit (live demo): `ce89562`
Team members present (live demo): Scrum Team 6

## Gap Log

| # | Step in README / NOTES.md | What happened | Root cause | Fix (PR link) |
|---|---|---|---|---|
| 1 | Week 13 dry run (Dec 3) | Could not SSH into the class servers; the dry run did not happen | Class servers were down for every team | Passion set up a replacement VM; rebuild retested on Dec 9 |
| 2 | Step 3: Create the Kubernetes Cluster | `k3d cluster create` built a single-node cluster, so there was no `agent-0` to stop in the node failure drill | `--agents 2` was missing from the README command | Added `--agents 2` ([#81](https://github.com/xion2633-max/inet4031-team6/pull/81)) |
| 3 | Step 3: Verify the cluster | `kubectl config current-con` would fail with an unknown command error | Typo in the README; an earlier fix was overwritten by a later README edit | Changed to `kubectl config current-context` ([#81](https://github.com/xion2633-max/inet4031-team6/pull/81), again in [#83](https://github.com/xion2633-max/inet4031-team6/pull/83)) |
| 4 | Step 6: Deploy Kubernetes Manifests | `kubectl apply -f manifests/` printed an "apiVersion not set" error | `flask-securitycontext-patch.yaml` is a patch fragment, not a standalone resource, but it lives in `manifests/` | Expected; the next README command applies it with `kubectl patch`. Documented in Step 6. Future fix: move patch files to `manifests/patches/` |
| 5 | Step 10: Node Failure Drill | k6 ended with "thresholds on metrics 'http_req_failed' have been crossed" (1.15% failed on Dec 9) | The k3d serverlb is a layer 4 load balancer and cannot retry requests on connections already open to the stopped node | Expected result, explained in NOTES.md (Criterion 2) with `evidence/serverlb-config.txt`; TA confirmed ~1% with explanation is acceptable |
| 6 | Step 10: Node Failure Drill (PDB evidence) | `kubectl get pdb` would return "No resources found" | The PDB was on an unmerged branch (`issue-51-flask-pdb`) | PDBs for Flask and nginx added in `manifests/pdb.yaml` |
| 7 | Whole demo (Dec 10) | Rebuild plus tests took about 30 to 35 minutes, over the 15 to 20 minute target | Every README step typed by hand, and the full k6 tests run live | See "What we would do differently" |

## What we would do differently

We would automate the rebuild with one script (or the Ansible playbook) instead of running each README step by hand, and use shorter k6 runs for the demo while keeping the full runs as saved evidence. We would also schedule the dry run earlier, so a server outage like Dec 3 would leave time to rehearse again.

---

## Before the Rebuild: What Lives Outside Git

| Item | Where it must be documented | Done? |
|---|---|---|
| GitHub sign-in on the rebuild VM (`gh auth login`, then `gh auth logout` at the end) | README | [ ] |
| Who on the team signs in during the slot | README | [ ] |
| Exact `k3d cluster create` command with every flag, including `--subnet 100.97.6.0/24` | README Step 3 | [x] |
| Which kube context / kubeconfig the commands expect | README Step 3 | [x] |
| Prometheus `helm install` command and `week-5/prometheus-values.yaml` | README Step 5 | [x] |
| Docker image build and `k3d image import` commands for every image tag our manifests use | README Step 4 | [x] |
| Database seed command (Week 9 dataset) and any schema changes, and whether each is safe to run twice | NOTES.md | [ ] |
| Secrets: how they are created | `manifests/db-secret.yaml`, `manifests/flask-secret.yaml` | [x] |
| Python `requirements.txt` committed, and how to create the venv | `week-2/app/requirements.txt` | [x] |
| GitHub settings (branch protection, repo secrets) recorded | NOTES.md | [ ] |
| Port-forward commands and ports (Prometheus `9096:80`) | NOTES.md | [x] |
| Database index from Week 9 (`idx_incidents_status_created`) and `pg_stat_statements` setting come back | NOTES.md / manifests | [ ] |
| Capstone objects (HPA, PodDisruptionBudgets, probes, NetworkPolicies) applied from files in the repo | `manifests/` | [x] |
| File permissions: `COPY --chmod=644` in Dockerfiles, or a `chmod` step | Dockerfile / NOTES.md | [ ] |
| Ansible playbooks and OpenTofu code labeled **reference-only / [PREDICT ONLY]** | README | [ ] |

---

## Proof of Life (live demo, Dec 10)

| Check | Command | Result |
|---|---|---|
| Three nodes `Ready` | `kubectl get nodes` | [x] Pass |
| HPA exists | `kubectl get hpa` | [x] Pass |
| PodDisruptionBudgets exist | `kubectl get pdb` | [x] Pass |
| `/health` returns 200 on our Kubernetes port | `curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8096/health` | [x] Pass |
| A k6 run completes | `k6 run capstone/networking-cloud/k6/baseline.js` | [x] Pass |

## Rebuild Checklist

- [x] Repo cloned into a fresh location on a clean VM
- [x] Every step taken from the README, nothing from memory
- [x] Every app change came back (images, manifests, HPA, PDBs, NetworkPolicies)
- [ ] Gap log filled in as we went, not afterward (filled in from notes after the demo)
- [x] Every gap fixed by pull request or documented in the README
- [x] Proof of life passed
- [x] Rehearsed from the fixed README before Week 14 (Dec 9)
