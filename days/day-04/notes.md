# Day 4 — Kubernetes Application Lifecycle Management: command log

Assignment: deploy ClaimDesk on a self-built kubeadm cluster, publish v1/v2 Docker
images, then demonstrate rolling update, rollback, manual scaling and self-healing.
This file is the "commands executed" half of the submission; the screenshots in
`screenshots/` are the visual half.

## Environment

- **kmaster** (control plane) + **kworker** — two Ubuntu EC2 VMs, kubeadm v1.36.8
- **Management EC2** — Docker build machine (images built/pushed here; the k8s nodes only run kubectl)
- Cluster built in the morning session: swap off, kernel modules (`overlay`, `br_netfilter`),
  sysctl flags, containerd, `kubeadm init` on master, Weave CNI, `kubeadm join` on worker
- Stack kept from the morning: postgres (deployment + ClusterIP service + secret) and
  `claimdesk-secret` (DATABASE_URL). Deliberately NOT deleted — the assignment's Task 4/5
  checks ("existing claim records remain accessible") depend on data surviving app changes.

---

## Task 1 — Build and publish v1

The Day-1 image was already published, so per the assignment it was reused: pulled back
and retagged as v1 (no rebuild needed).

```bash
cd /root/fde
git pull origin refs/heads/day-01-start          # sync clone with fork

docker pull gouthameppili/claimdesk:day1         # the verified Day-1 image
docker tag  gouthameppili/claimdesk:day1 gouthameppili/claimdesk:v1
docker push gouthameppili/claimdesk:v1           # first push failed (auth) — see Troubleshooting
docker login -u gouthameppili                    # re-auth
docker push gouthameppili/claimdesk:v1           # -> v1: digest sha256:cc980f...
```

Verified locally against a throwaway Postgres container (same pattern as Day 1):

```bash
docker network create day4net
docker run -d --name pg4 --network day4net \
  -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=claimdesk123 -e POSTGRES_DB=claimdesk \
  postgres:16-alpine
docker run -d --name app4 --network day4net -p 8090:8000 \
  -e DATABASE_URL='postgresql://postgres:claimdesk123@pg4:5432/claimdesk' \
  gouthameppili/claimdesk:v1

curl http://localhost:8090/claims          # GET  -> []            (empty, healthy)
curl -i -X POST http://localhost:8090/claims -H 'Content-Type: application/json' \
  -d '{"policy_number":"MM-POL-99999","customer_name":"Test User","claim_type":"motor","amount":"1500.00","description":"Day Four Verification Claim"}'
                                           # POST -> HTTP 201 Created
curl http://localhost:8090/claims          # GET  -> claim, description in ORIGINAL case  <- v1 behaviour
```

**Observed/learned:** v1 keeps the description exactly as submitted.

## Task 2 — Build and publish v2 (lowercase descriptions)

Code change (committed to the fork as `7a8a0d7`, in `claims-app/app/main.py`,
`list_claims`):

```python
    rows = conn.execute("SELECT * FROM claims ORDER BY id DESC LIMIT %s", (limit,)).fetchall()
    # v2 behaviour: descriptions are shown in lowercase.
    for row in rows:
        row["description"] = row["description"].lower()
    return rows
```

Only the listing endpoint changed; POST and single-claim GET keep original behaviour.

```bash
docker build -t gouthameppili/claimdesk:v2 /root/fde/claims-app
docker run -d --name app5 --network day4net -p 8091:8000 \
  -e DATABASE_URL='postgresql://postgres:claimdesk123@pg4:5432/claimdesk' \
  gouthameppili/claimdesk:v2

curl http://localhost:8090/claims          # v1: "Day Four Verification Claim"   (original)
curl http://localhost:8091/claims          # v2: "day four verification claim"   (lowercase)  <- v2 behaviour
docker push gouthameppili/claimdesk:v2     # -> v2: digest sha256:1eab79...
docker rm -f app4 app5 pg4; docker network rm day4net   # test bench cleaned up
```

Docker Hub then contained: `day1`, `v1`, `v2`.

---

## Task 3 — Deploy v1 on Kubernetes (2 replicas)

```bash
kubectl delete deployment claimdeploy      # remove the instructor's app (its pods go with it)
kubectl delete pod gouthampod              # remove the morning's nginx test pod

kubectl create deployment claimdeploy --image=gouthameppili/claimdesk:v1 --replicas=2
kubectl set env deployment/claimdeploy --from=secret/claimdesk-secret   # inject DATABASE_URL
kubectl set env deployment/claimdeploy ENABLE_CRASH_ENDPOINT=true       # arm POST /admin/crash for Task 7
kubectl rollout status deployment/claimdeploy
kubectl get po -o wide                     # 2/2 Running (all on kworker; master has a NoSchedule taint)
kubectl get svc claim-service              # NodePort 30080, unchanged

curl <service-ClusterIP>/claims            # the morning's claim (Priya Nair, id 1) STILL THERE
curl -i -X POST http://<service-ClusterIP>/claims -H 'Content-Type: application/json' \
  -d '{"policy_number":"MM-POL-55555","customer_name":"Kavya Menon","claim_type":"health","amount":"22000.00","description":"Day Four Cluster Check"}'
                                           # -> 201, id 2
```

**Observed/learned:** swapping the whole application layer under a live database lost no
data — the claim-service reconnected to the new pods automatically because the selector
(`app=claimdeploy`) matched again. Pods are stateless; postgres is the state.

## Task 4 — Rolling update v1 -> v2

```bash
kubectl set image deployment/claimdeploy claimdesk=gouthameppili/claimdesk:v2
kubectl rollout status deployment/claimdeploy       # "successfully rolled out"
kubectl get rs                                      # new RS scaled to 2, old RS to 0
kubectl rollout history deployment/claimdeploy      # revisions recorded
curl <service-ClusterIP>/claims                     # descriptions LOWERCASE, both claims intact
```

(Watch command used in a second terminal: `kubectl get pods -w` — captured the rolling
pattern: one new pod goes `Pending -> ContainerCreating -> Running`, *then* one old pod
`Terminating`, pair by pair.)

**Gotcha:** the container name is `claimdesk` (auto-named after the deployment), so the
correct syntax is `claimdesk=<image>`; `claim=<image>` fails with
`unable to find container named "claim"`.

**Observed/learned — the ReplicaSet history:**
`kubectl get rs` showed FOUR ReplicaSets, because every pod-template change creates a new
revision: rev1 = create (v1), rev2 = +DATABASE_URL, rev3 = +ENABLE_CRASH_ENDPOINT,
rev4 = image v2. Old revisions stay in history at 0 replicas — that stored history is
what makes rollback instant.

## Task 5 — Rollback v2 -> v1

```bash
kubectl rollout undo deployment/claimdeploy          # back to the previous revision's template
kubectl rollout status deployment/claimdeploy
kubectl get rs                                       # old RS back at 2, v2's RS at 0 (kept in history)
kubectl rollout history deployment/claimdeploy
curl <service-ClusterIP>/claims                      # descriptions back to ORIGINAL case, data intact
```

**Observed/learned:** the rollback reused the *old* ReplicaSet (pods reappeared with the
same hash `84cb8ffc79-*` — the recipe is reused, not rebuilt). v2 was never "uninstalled";
it is parked at 0 replicas and can be re-applied anytime. Wrinkle: the undo itself is
recorded as a new revision, so history showed revisions 1, 2, 4, 5.

## Task 6 — Manual scaling (2 -> 5 -> 1)

```bash
kubectl scale deployment/claimdeploy --replicas=5
kubectl get po -o wide                # 5 pods Running, spread across the worker node
curl <service-ClusterIP>/claims       # app answers, same data

kubectl scale deployment/claimdeploy --replicas=1
kubectl get pods -w                   # watched 4 pods go Terminating one by one
kubectl get po -o wide                # exactly 1 pod left
curl <service-ClusterIP>/claims       # still answers with the same two claims
```

**Observed/learned:** scaling only changes ONE number in the Deployment spec; the
ReplicaSet creates/terminates pods from the same template. The app answered identically
at 5 pods and 1 pod — proof the pods are stateless and any pod can serve any request.
(All pods land on kworker because the control-plane node is tainted NoSchedule.)

## Task 7 — Self-healing (replacement pod vs container restart)

```bash
kubectl scale deployment/claimdeploy --replicas=3

# Event A: delete a pod -> REPLACEMENT pod
kubectl delete pod claimdeploy-84cb8ffc79-26qrd
#   in `kubectl get pods -w`: old pod Terminating, NEW pod (new name, e.g. -ht7zs)
#   appears Pending -> ContainerCreating -> Running

# Event B: crash a container -> KUBELET restart, same pod
POD=$(kubectl get po -l app=claimdeploy -o jsonpath='{.items[0].metadata.name}')
PODIP=$(kubectl get po $POD -o jsonpath='{.status.podIP}')
curl -i -X POST http://$PODIP:8000/admin/crash     # -> "Empty reply from server"
                                                   #    (the app killed itself mid-response)
kubectl get po                                     # SAME pod name, RESTARTS counter = 1
curl <service-ClusterIP>/claims                    # fully recovered, zero manual action
```

**Observed/learned — the two healers at two layers:**

| | Replacement pod | Container restart |
|---|---|---|
| Who acted | ReplicaSet controller (cluster level) | kubelet (on that node) |
| Result | brand-new pod object: new name, new IP | same pod: same name/IP, RESTARTS +1 |
| Contract broken | "keep N pods with this template" | "keep this container running" (restartPolicy: Always) |

---

## Evidence map (submission requirements -> screenshots)

| # | Requirement | Screenshot file(s) in `screenshots/` |
|---|---|---|
| 1 | Docker Hub with v1 + v2 | `t1-dockerhub-tags.png` |
| 2 | Successful deployment of v1 | `t3-deploy-wide.png`, `t3-po-svc.png`, `t3-curl-claim.png` |
| 3 | Rolling update v1 -> v2 | `t4-rollout-w.png`, `t4-get-rs.png`, `t4-history.png` |
| 4 | API responses: difference between versions | `t2-side-by-side.png` (local), `t4-curl-lowercase.png` + `t5-curl-original.png` (cluster) |
| 5 | Rollback v2 -> v1 | `t5-rs-flip.png`, `t5-curl-original.png` |
| 6 | Scaling 2 -> 5, then 5 -> 1 | `t6-five-pods.png`, `t6-scale-down-w.png`, `t6-one-pod-curl.png` |
| 7 | Recovery after pod deletion + container failure | `t7-replacement-w.png`, `t7-crash-restart.png` |

## Troubleshooting log

1. **`docker push` failed: `insufficient_scope: authorization failed`** — the Day-1
   Docker Hub login had expired on the management EC2. Fixed with `docker login -u
   gouthameppili` (Login Succeeded), then both pushes landed.
2. **`kubectl set image ... claim=...` -> `unable to find container named "claim"`** —
   the container inside the pod is named after the deployment (`claimdesk`); fixed by
   using `claimdesk=gouthameppili/claimdesk:v2`.
3. **All app pods schedule on kworker only** — not an error: the control-plane node has
   the `node-role.kubernetes.io/control-plane:NoSchedule` taint by design.
4. **First `kubeadm` apt repo attempt returned 403** — `$KUBERNETES_VERSION` was unset,
   producing an invalid URL (`stable://deb`); fixed by exporting the version.
