# Day 4 — Kubernetes lifecycle: commands executed

Environment: kubeadm cluster (kmaster + kworker, v1.36.8, Weave CNI), built in the
morning session. ClaimDesk v1/v2 images built and pushed from the management EC2
(Docker Hub: `gouthameppili/claimdesk`). Postgres + secrets kept from the morning
session; data survives all app changes below.

## Task 1 — v1 (reuse the Day-1 image)

```bash
docker pull gouthameppili/claimdesk:day1
docker tag  gouthameppili/claimdesk:day1 gouthameppili/claimdesk:v1
docker push gouthameppili/claimdesk:v1
```

Verified locally (throwaway postgres + v1 container):

```bash
curl http://localhost:8090/claims     # GET  -> []
curl -i -X POST http://localhost:8090/claims -H 'Content-Type: application/json' \
  -d '{"policy_number":"MM-POL-99999","customer_name":"Test User","claim_type":"motor","amount":"1500.00","description":"Day Four Verification Claim"}'
                                      # POST -> HTTP 201
curl http://localhost:8090/claims     # description in ORIGINAL case  (v1 behaviour)
```

## Task 2 — v2 (lowercase descriptions)

Code change in `claims-app/app/main.py` (`list_claims`): `row["description"] = row["description"].lower()` — listing endpoint only (commit `7a8a0d7`).

```bash
docker build -t gouthameppili/claimdesk:v2 /root/fde/claims-app
docker push gouthameppili/claimdesk:v2

curl http://localhost:8090/claims     # v1: "Day Four Verification Claim"  (original)
curl http://localhost:8091/claims     # v2: "day four verification claim"  (lowercase)
```

## Task 3 — Deploy v1 on the cluster (2 replicas)

```bash
kubectl delete deployment claimdeploy                 # remove instructor's app
kubectl delete pod gouthampod                         # remove test pod
kubectl create deployment claimdeploy --image=gouthameppili/claimdesk:v1 --replicas=2
kubectl set env deployment/claimdeploy --from=secret/claimdesk-secret
kubectl set env deployment/claimdeploy ENABLE_CRASH_ENDPOINT=true   # arms /admin/crash for Task 7
kubectl rollout status deployment/claimdeploy
kubectl get po -o wide                                # 2/2 Running (on kworker; master is tainted)
curl <service-ClusterIP>/claims                       # morning's claim still there (data survived)
```

## Task 4 — Rolling update v1 -> v2

```bash
kubectl set image deployment/claimdeploy claimdesk=gouthameppili/claimdesk:v2
kubectl rollout status deployment/claimdeploy         # one new pod up -> one old pod down, pair by pair
kubectl get rs                                        # new RS at 2, old RS at 0
kubectl rollout history deployment/claimdeploy
curl <service-ClusterIP>/claims                       # descriptions LOWERCASE, both claims intact
```

Note: four ReplicaSets existed because every pod-template change creates a revision
(create, +DATABASE_URL, +ENABLE_CRASH_ENDPOINT, +v2 image).

## Task 5 — Rollback v2 -> v1

```bash
kubectl rollout undo deployment/claimdeploy
kubectl rollout status deployment/claimdeploy
kubectl get rs                                        # old RS back at 2, v2's RS at 0 (kept)
curl <service-ClusterIP>/claims                       # descriptions back to ORIGINAL case
```

## Task 6 — Manual scaling 2 -> 5 -> 1

```bash
kubectl scale deployment/claimdeploy --replicas=5
kubectl get po -o wide                                # 5 Running
curl <service-ClusterIP>/claims                       # app answers
kubectl scale deployment/claimdeploy --replicas=1
kubectl get pods -w                                   # 4 pods Terminating
curl <service-ClusterIP>/claims                       # still answers with 1 pod
```

## Task 7 — Self-healing

```bash
kubectl scale deployment/claimdeploy --replicas=3

kubectl delete pod <pod-name>                         # -> ReplicaSet creates a REPLACEMENT pod
                                                      #    (new name, new IP — seen in `get pods -w`)

POD=$(kubectl get po -l app=claimdeploy -o jsonpath='{.items[0].metadata.name}')
PODIP=$(kubectl get po $POD -o jsonpath='{.status.podIP}')
curl -i -X POST http://$PODIP:8000/admin/crash        # -> "Empty reply from server" (self-kill)
kubectl get po                                        # SAME pod, RESTARTS = 1 (kubelet restart)
curl <service-ClusterIP>/claims                       # recovered, no manual action
```

Replacement pod = new pod object by the ReplicaSet controller; container restart = same
pod, RESTARTS counter +1, by the kubelet.

## Evidence map (screenshots/)

| Requirement | Screenshot |
|---|---|
| Docker Hub with v1 + v2 | `t1-dockerhub-tags.png` |
| Deployment of v1 | `t3-deploy-wide.png` (+ `t3-po-svc.png`, `t3-curl-claim.png`) |
| Rolling update v1 -> v2 | `t4-rollout-w.png` (+ `t4-get-rs.png`, `t4-curl-lowercase.png`) |
| API difference between versions | `t2-side-by-side.png` |
| Rollback v2 -> v1 | `t5-rs-flip.png`, `t5-curl-original.png` |
| Scaling 2 -> 5, 5 -> 1 | `t6-five-pods.png`, `t6-scale-down-w.png` |
| Self-healing (pod deletion + crash) | `t7-replacement-w.png`, `t7-crash-restart.png` |

## Troubleshooting

- `docker push` → `insufficient_scope`: Day-1 login had expired; fixed with `docker login`.
- `kubectl set image ... claim=...` → `unable to find container named "claim"`: the
  container is named `claimdesk` (after the deployment); use `claimdesk=<image>`.
