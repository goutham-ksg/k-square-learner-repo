# Day 2 notes — Kubernetes on AWS (EKS) + the answers days/day-01/task.md expects

Session date: 15 Dec 2026. Cloud: AWS Mumbai (ap-south-1) instead of the course's
default GCP — same Day 1 task, AWS equivalents: EKS instead of GKE, Amazon ECR instead
of Google Artifact Registry.

## Answers to the three questions `days/day-01/task.md` grades

### 1. Image size before and after, and the user it runs as

- `claimdesk:before` (starter Dockerfile): **1.75GB**
- `claimdesk:day1` (multi-stage, python:3.12-slim): **252MB** — ~86% smaller
- `docker run --rm claimdesk:day1 whoami` → **appuser** (uid 10001, not root)

Full Docker write-up: [days/day-01/notes.md](../day-01/notes.md).

### 2. App pod deletion — `kubectl get pods -o wide`, before and after

BEFORE:
```
NAME                        READY   STATUS    RESTARTS   AGE   IP              NODE
claimdesk-89b4fc7cc-2s52r   1/1     Running   0          36m   192.168.42.94   ip-192-168-48-191...
claimdesk-89b4fc7cc-xqgnx   1/1     Running   0          35m   192.168.39.172  ip-192-168-48-191...
postgres-5b8785d7fd-7fcrl   1/1     Running   1          41m   192.168.4.97    ip-192-168-17-29...
```
`kubectl delete pod claimdesk-89b4fc7cc-2s52r` — the ReplicaSet immediately created a replacement:
```
NAME                        READY   STATUS    RESTARTS   AGE   IP              NODE
claimdesk-89b4fc7cc-tx4qf   1/1     Running   0          3s    192.168.9.235   ip-192-168-17-29...
claimdesk-89b4fc7cc-xqgnx   1/1     Running   0          35m   192.168.39.172  ip-192-168-48-191...
postgres-5b8785d7fd-7fcrl   1/1     Running   1          41m   192.168.4.97    ip-192-168-17-29...
```
One sentence: the deployment self-healed — a new claimdesk pod started automatically,
landing even on a different worker node than the deleted one (see NODE column), which is
why the app runs 2 replicas: one can fail while the other keeps serving.

### 3. What happened to the claims when the Postgres pod was deleted

After `kubectl delete pod postgres-5b8785d7fd-7fcrl`, the ReplicaSet replaced the database
pod, and `curl localhost:8080/claims` returned `[]` (empty). Postgres kept its data in an
`emptyDir` volume, which lives and dies with the pod, so the claims were wiped and the app
recreated an empty table on the next request. This is expected on Day 1 — persistence is
fixed on Days 2 and 4 (persistent volume / managed database).

## How the deployment was done

1. **Verified the existing setup**: `aws sts get-caller-identity`, `eksctl get cluster`,
   `kubectl get nodes -o wide`, ECR repo/image checks — cluster `vilas-cluster`, IAM role
   `eksroleec2`, image `891807086210.dkr.ecr.ap-south-1.amazonaws.com/dev/claimdesk:day1`
   (digest `sha256:abc284...`) all healthy.
2. **Wiped the demo state** (deployments, services, secrets, ConfigMaps left by an earlier
   classroom demo) so the task ran from scratch.
3. **Completed the task TODOs**:
   - `k8s/app.yaml`: `replicas: 1 -> 2`, image -> ECR URI (TODOs 2 and 3)
   - `k8s/config.yaml`: password filled in both `POSTGRES_PASSWORD` and `DATABASE_URL` (TODO 1)
   - Postgres deployed with the repo's own `k8s/postgres.yaml`, unchanged
4. **Deployed in order**: `kubectl apply -f k8s/config.yaml -f k8s/postgres.yaml -f k8s/app.yaml`
   then `kubectl rollout status` — 2 claimdesk pods + 1 postgres pod Running.
5. **Seeded**: `python3 scripts/seed.py http://localhost:8080` through
   `kubectl port-forward svc/claimdesk 8080:80` — created the 4 sample claims and read them
   back with `curl localhost:8080/claims`.
6. **Break tests**: as documented in the answers above.

## Problems hit during the session and how they were fixed

- **`0/3 nodes are available: 3 Too many pods`** — EKS gives every pod a real VPC IP
  address; t3.micro nodes only have a few spare IPs after system pods (kube-proxy, aws-cni,
  ebs-csi) take theirs. Fixed by scaling the node group 3 -> 4
  (`aws eks update-nodegroup-config --scaling-config desiredSize=4,...`).
- **CrashLoop after editing `config.yaml`** — editing a file does nothing until
  `kubectl apply -f k8s/config.yaml` runs; and after applying, running pods keep their old
  env until `kubectl rollout restart deployment/claimdesk`. Both steps fixed it
  (in between, the pods CrashLooped with database connection errors).
- **Double port-forward** — two background `kubectl port-forward` processes fought over
  port 8080 (the first died with its pod during the break test). Fixed with
  `pkill -f "kubectl port-forward"` and one clean restart.
- **Seed script dependency** — `httpx` is dev-only (not in the runtime image by design),
  so the script runs from the repo with a throwaway venv; `apt install python3.12-venv`
  was needed first on the EC2.

## Cost hygiene

EKS control plane + worker nodes bill hourly (~$0.15–0.17/hr for this setup: control
plane $0.10, 4 × t3.micro workers, public IPv4 addresses). Cleanup step after the notes
were captured and the work was pushed to GitHub:
`eksctl delete cluster --name vilas-cluster --region ap-south-1 --wait`
(verified afterwards with `aws eks list-clusters --region ap-south-1` returning `[]`).
