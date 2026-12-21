# Day 5 — HPA, NetworkPolicies, RDS in a new region

Instructor's task: new DB cluster in a new region working with the claims app + HPA +
network policies. Cluster: kubeadm (kmaster + kworker) in eu-central-1. Database: RDS
PostgreSQL in eu-west-1 (Ireland).

## Part 1 — HPA

```bash
kubectl apply -f hpa-deployment.yaml     # single claimdesk container, requests.cpu 150m / limits.cpu 400m
kubectl apply -f hpa.yaml                # min 1, max 10, target 40% CPU

kubectl top pod                          # claimdeploy: 2m CPU, 42Mi
kubectl get hpa                          # cpu: 3%/40%   MINPODS 1  MAXPODS 10  REPLICAS 1
```

HPA needs Metrics Server (`kubectl top`) and CPU **requests** on the container — without
them it shows `cpu: <unknown>/40%`. Under load it scaled to 10 replicas and back down.

## Part 2 — NetworkPolicies (np.yaml)

| Policy | Allows |
|---|---|
| `default-deny-all` | nothing unspecified (in + out) |
| `allow-claimdesk-ingress` | inbound TCP 8000 to app pods |
| `allow-claimdesk-dns` | outbound DNS, TCP/UDP 53 |
| `allow-claimdesk-to-rds-egress` | outbound TCP 5432 — `ipBlock: 0.0.0.0/0`, since the DB is external |

```bash
kubectl apply -f np.yaml
kubectl get networkpolicy
```

Both sides (egress + ingress) must permit a connection; DNS must stay open because the
RDS endpoint is a hostname.

## Part 3 — Database: in-cluster pod → RDS in eu-west-1

```bash
kubectl taint node kmaster node-role.kubernetes.io/control-plane:NoSchedule-   # untaint master
kubectl delete deploy --all                                                    # fresh start (pod data goes with the pod)

NEW_REGION="eu-west-1"
SG_ID=$(aws ec2 describe-security-groups --region $NEW_REGION \
  --filters "Name=group-name,Values=default" \
  --query "SecurityGroups[0].GroupId" --output text)           # sg-0f63a9799d6d4a6f8

aws ec2 authorize-security-group-ingress --region $NEW_REGION \
  --group-id $SG_ID --protocol tcp --port 5432 --cidr 0.0.0.0/0    # lab shortcut only

aws rds create-db-instance --region $NEW_REGION \
  --db-instance-identifier claims-db-west \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --master-username postgres \
  --master-user-password '<RDS_PASSWORD>' \
  --allocated-storage 20 \
  --db-name claimsdb \
  --publicly-accessible \
  --vpc-security-group-ids $SG_ID

aws rds wait db-instance-available --region $NEW_REGION \
  --db-instance-identifier claims-db-west                      # ~5–8 min

DB_ENDPOINT=$(aws rds describe-db-instances --region $NEW_REGION \
  --db-instance-identifier claims-db-west \
  --query "DBInstances[0].Endpoint.Address" --output text)
# claims-db-west.cng0mm2e8loy.eu-west-1.rds.amazonaws.com
```

Point the app at it — Secret only, no code change (app reads `DATABASE_URL` from env):

```bash
kubectl create secret generic claimdesk-secret \
  --from-literal=DATABASE_URL='postgresql://postgres:<RDS_PASSWORD>@claims-db-west.cng0mm2e8loy.eu-west-1.rds.amazonaws.com:5432/claimsdb' \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl get secret claimdesk-secret             # DATA must be 1

kubectl apply -f hpa-deployment.yaml -f hpa.yaml -f np.yaml

SVC_IP=$(kubectl get svc claim-service -o jsonpath='{.spec.clusterIP}')
curl -i -X POST "http://${SVC_IP}/claims" -H "Content-Type: application/json" \
  -d '{"policy_number":"POL-201","customer_name":"Goutham","claim_type":"health","amount":500}'
                                                # HTTP/1.1 201 Created  {"id":1, ...}
curl "http://${SVC_IP}/claims"                  # record read back from RDS in Ireland
```

## Key distinctions

- Created a **separate RDS instance** in a new region = cross-region **connectivity**,
  NOT a cross-region read replica / failover (Multi-AZ, replicas, DR were material topics only).
- Credentials live in a **Kubernetes Secret**, not AWS Secrets Manager (material topic only).
- Provisioned with **AWS CLI**, not Terraform (RDS is a natural Terraform target — Day 3 pattern).
- Lab-only settings: `publicly-accessible`, `0.0.0.0/0` on 5432, no Multi-AZ/backups.

## Troubleshooting

- `-bash: !@claims: event not found` + secret `DATA: 0` — bash history expansion ate the
  `!` in double quotes; **single quotes** fixed it (an empty secret CrashLoops the app).
- HPA `<unknown>/40%` — no Metrics Server + no CPU requests; fixed by both.
- Terminal "stuck" after `create-db-instance` — output was in the `less` pager; press `q`.
- Pods stuck in Terminating after `delete deploy --all` — graceful shutdown; they don't return.

## Cleanup

```bash
aws rds delete-db-instance --region eu-west-1 \
  --db-instance-identifier claims-db-west --skip-final-snapshot
aws rds wait db-instance-deleted --region eu-west-1 \
  --db-instance-identifier claims-db-west

aws ec2 revoke-security-group-ingress --region eu-west-1 \
  --group-id sg-0f63a9799d6d4a6f8 --protocol tcp --port 5432 --cidr 0.0.0.0/0
```
