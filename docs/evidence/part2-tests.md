# ShopLite Kubernetes Part 2 evidence

Collected on the `shoplite` Minikube profile on 2026-12-07 (Asia/Karachi).
The profile uses Calico and its node subnet is `192.168.67.0/24`. The MetalLB
pool is `192.168.67.200-192.168.67.210`; Traefik received `192.168.67.200`.

## 1. Traefik gets an external address

Command:

```bash
kubectl get svc -n traefik traefik
```

Observed:

```text
NAME      TYPE           CLUSTER-IP      EXTERNAL-IP      PORT(S)
traefik   LoadBalancer   10.105.93.166   192.168.67.200   80:30642/TCP,443:30362/TCP
```

Traefik was installed with chart version `42.3.0`.

## 2–3. Ingress host routing

Commands and observed status codes:

```bash
curl -I -H 'Host: shoplite.test' http://192.168.67.200
# HTTP/1.1 200 OK
curl -i http://192.168.67.200
# HTTP/1.1 404 Not Found (Traefik default route)
```

## 4. No ShopLite Service has a node port

Command and observed output:

```bash
kubectl get svc -n shoplite
```

```text
NAME        TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)
catalog     ClusterIP   10.104.53.181    <none>        3000/TCP
frontend    ClusterIP   10.98.126.154    <none>        80/TCP
inventory   ClusterIP   10.111.233.119   <none>        8081/TCP
orders      ClusterIP   10.105.113.112   <none>        8082/TCP
postgres    ClusterIP   10.96.103.146    <none>        5432/TCP
```

## 5. Traffic reaches multiple frontend Pods

I sent 50 requests through Traefik and counted each frontend Pod's access log
lines since the request start time:

```bash
LB=192.168.67.200
START=$(date -u +%Y-%m-%dT%H:%M:%SZ)
for i in $(seq 1 50); do curl -s -o /dev/null -H 'Host: shoplite.test' "http://${LB}/"; done
kubectl get pods -n shoplite -l app=frontend -o name | while read pod; do
  printf '%s ' "$pod"
  kubectl logs -n shoplite "$pod" --since-time="$START" | wc -l
done
```

Observed counts:

```text
pod/frontend-65b4c8ccff-65z7g 25
pod/frontend-65b4c8ccff-kt8m5 25
```

## 6–7. Metrics and autoscalers

Commands:

```bash
kubectl top pods -n shoplite
kubectl get hpa -n shoplite
```

Observed metrics included CPU and memory for every running Pod. A representative
`kubectl top pods -n shoplite` snapshot was:

```text
POD                         CPU(cores)   MEMORY(bytes)
catalog-7cc99b7b6b-9lr7w    2m           45Mi
catalog-7cc99b7b6b-qrt5j    2m           47Mi
frontend-65b4c8ccff-65z7g   1m           4Mi
frontend-65b4c8ccff-d9xp9   1m           5Mi
inventory-66b677cfdc-bf2mq  1m           12Mi
inventory-66b677cfdc-nnpll  1m           3Mi
orders-b7f88b5f5-6dccc      5m           128Mi
orders-b7f88b5f5-z7thg      5m           130Mi
postgres-0                  11m          37Mi
```

The HPA snapshot after scaling down was:

```text
NAME        REFERENCE              TARGETS       MINPODS   MAXPODS   REPLICAS
catalog     Deployment/catalog     cpu: 3%/60%   2         5         2
frontend    Deployment/frontend    cpu: 2%/60%   2         5         2
inventory   Deployment/inventory   cpu: 2%/60%   2         5         2
orders      Deployment/orders      cpu: 2%/60%   2         5         2
```

## 8–9. Scale up and down

I raised `CONCURRENCY` to 100 in `loadgen-config`, then started and stopped the
generator. The observed `kubectl get hpa -n shoplite -w` output included:

```text
frontend   Deployment/frontend   cpu: 325%/60%   2   5   2
catalog    Deployment/catalog    cpu: 265%/60%   2   5   2
frontend   Deployment/frontend   cpu: 325%/60%   2   5   5
catalog    Deployment/catalog    cpu: 265%/60%   2   5   5
inventory  Deployment/inventory  cpu: 2%/60%     2   5   2
orders     Deployment/orders     cpu: 2%/60%     2   5   2
```

After `kubectl scale deployment/loadgen --replicas=0 -n shoplite`, both
frontend and catalog returned to two replicas; inventory and orders remained at
two. The final HPA snapshot is recorded in tests 6–7 above. A screen recording
or screenshots of the live watch are included below. These PNG captures are
rendered from the unedited raw watch output in
[`hpa-scaling-session.txt`](hpa-scaling-session.txt).

![HPA scale-up captured output](hpa-scale-up.png)

![HPA scale-down captured output](hpa-scale-down.png)

## 10. Trigger a backup

Commands:

```bash
kubectl create job --from=cronjob/db-backup db-backup-now -n shoplite
kubectl wait --for=condition=complete job/db-backup-now -n shoplite --timeout=3m
kubectl get job db-backup-now -n shoplite
```

Observed:

```text
NAME           STATUS     COMPLETIONS   DURATION
db-backup-now  Complete   1/1           4s
```

The PVC held timestamped, compressed `shopdb-*.sql.gz` files. The CronJob uses
`TZ=Asia/Karachi`, so generated names follow Pakistan local time.

## 11. Restore and compare order counts

For the Minikube hostpath volume, I pinned the temporary client to
`shoplite-m03`, where the backup PVC was provisioned. Its credentials came from
the existing Secret; no password was placed in the command or Git.

```bash
kubectl apply -f - <<'YAML'
apiVersion: v1
kind: Pod
metadata:
  name: restore-check-client
  namespace: shoplite
  labels:
    app: restore-check-client
spec:
  nodeName: shoplite-m03
  restartPolicy: Never
  containers:
    - name: client
      image: postgres:17-alpine
      command: ["sh", "-c", "sleep 600"]
      envFrom:
        - secretRef:
            name: shoplite-db
      resources:
        requests: { cpu: 50m, memory: 64Mi }
        limits: { cpu: 100m, memory: 128Mi }
      volumeMounts:
        - name: backups
          mountPath: /backups
          readOnly: true
  volumes:
    - name: backups
      persistentVolumeClaim:
        claimName: db-backups
YAML
kubectl wait --for=condition=Ready pod/restore-check-client -n shoplite --timeout=2m
kubectl exec -n shoplite restore-check-client -- sh -c 'export PGUSER="$POSTGRES_USER" PGPASSWORD="$POSTGRES_PASSWORD" PGDATABASE="$POSTGRES_DB" PGHOST=postgres PGPORT=5432; createdb restore_check; latest=$(ls -1t /backups/shopdb-*.sql.gz | head -n 1); gzip -dc "$latest" | psql -v ON_ERROR_STOP=1 -d restore_check; psql -d shopdb -Atc "SELECT count(*) FROM orders"; psql -d restore_check -Atc "SELECT count(*) FROM orders"; dropdb restore_check'
kubectl delete pod -n shoplite restore-check-client
```

Observed: the dump restored successfully; `shopdb` had 2 orders and
`restore_check` also had 2 orders.

## 12. Backup retention

I created eight Jobs from `db-backup`, waiting for each to complete before
starting the next. The check used:

```bash
for run in 1 2 3 4 5 6 7 8; do
  job_name="db-backup-retention-${run}"
  kubectl create job --from=cronjob/db-backup "$job_name" -n shoplite
  kubectl wait --for=condition=complete "job/${job_name}" -n shoplite --timeout=3m
done
```

All eight Jobs completed. After a further backup, the PVC still held exactly
seven files:

```text
shopdb-2026-12-07-000910.sql.gz
shopdb-2026-12-07-000914.sql.gz
shopdb-2026-12-07-000918.sql.gz
shopdb-2026-12-07-000923.sql.gz
shopdb-2026-12-07-000927.sql.gz
shopdb-2026-12-07-000932.sql.gz
shopdb-2026-12-07-001120.sql.gz
```

## 13. Helm bonus

The chart was linted and rendered, then installed over the already-applied
Kubernetes resources using `--take-ownership`. I upgraded one value and rolled
back to revision 1:

```bash
helm lint charts/shoplite
helm template shoplite ./charts/shoplite -n shoplite \
  -f charts/shoplite/values-local.yaml >/tmp/shoplite-rendered.yaml
helm upgrade --install --take-ownership shoplite ./charts/shoplite \
  --namespace shoplite -f charts/shoplite/values-local.yaml --wait
helm upgrade shoplite ./charts/shoplite --namespace shoplite \
  -f charts/shoplite/values-local.yaml --set loadgen.concurrency=120 --wait
helm rollback shoplite 1 -n shoplite --wait
helm history shoplite -n shoplite
```

Observed release history:

```text
REVISION  STATUS      DESCRIPTION
1         superseded  Install complete
2         superseded  Upgrade complete
3         deployed    Rollback to 1
```

The app remained ready at two replicas for each service after rollback.
