# ShopLite

A tiny online shop split into five containers. The application is deliberately
minimal; the real work in this project is the Docker / AWS / CI side.

| Service   | Folder               | Stack                  | Port | Table      | Endpoints                                                     |
|-----------|----------------------|------------------------|------|------------|---------------------------------------------------------------|
| frontend  | `frontend/`          | React (Vite)           | 80   | –          | UI; calls `/api/<service>/...`                                |
| catalog   | `catalog-service/`   | Node.js + Express      | 3000 | `products` | `GET /health`, `GET /products`, `GET /products/:id`, `POST /products` |
| inventory | `inventory-service/` | Go, `net/http`         | 8081 | `stock`    | `GET /health`, `GET /stock/:productId`, `POST /stock/reserve` |
| orders    | `order-service/`     | Java 21, Spring Boot   | 8082 | `orders`   | `GET /health`, `GET /orders`, `POST /orders`                  |
| postgres  | –                    | `postgres:17-alpine`   | 5432 | all three  | –                                                             |

`POST /orders {"productId":1,"quantity":2}` → orders asks catalog for the price
(unknown product → `400`), asks inventory to reserve stock (not enough → `409`),
then saves the order with `total = price × quantity` and returns `201`.

## Configuration

Every value comes from the environment; see [`.env.example`](.env.example).
Copy it to `.env` (git-ignored) and set real values.

## Running without Docker (for app development only)

Needs Postgres, Node 22+, Go 1.26, Java 21 + Maven.

```bash
# 1. database
createdb shopdb && psql -d shopdb -f db/init.sql

# 2. backends (each in its own terminal, with DB_* exported)
cd catalog-service && npm install && npm start            # :3000
cd inventory-service && go run .                           # :8081
cd order-service && mvn spring-boot:run                    # :8082

# 3. frontend: Vite proxies /api/* to the backends like nginx will
cd frontend && npm install && npm run dev                  # :5173
```

The inventory binary also supports `inventory-service -healthcheck`, which
calls its own `/health` and exits 0/1, for use in a distroless `HEALTHCHECK`.

## Kubernetes Deployment

The manifests deploy ShopLite to a three-node Minikube cluster with Calico so
Kubernetes NetworkPolicies are enforced. The ECR images are tagged with short
Git commit SHAs; update the tags in `k8s/20-catalog.yaml`,
`k8s/21-inventory.yaml`, `k8s/22-orders.yaml`, and `k8s/30-frontend.yaml` when
deploying a different build.

### Prepare the cluster

```bash
minikube start -p shoplite --cni=calico --nodes=3 --kubernetes-version=v1.37.0
kubectl apply -f k8s/00-namespace.yaml
```

### Create credentials

Create `shoplite-db` directly in the cluster. Use the same strong password for
Postgres and the backend services, and do not commit the values:

```bash
kubectl create secret generic shoplite-db -n shoplite \
  --from-literal=POSTGRES_USER=shopuser \
  --from-literal=POSTGRES_PASSWORD='<strong-password>' \
  --from-literal=POSTGRES_DB=shopdb \
  --from-literal=DB_USER=shopuser \
  --from-literal=DB_PASSWORD='<strong-password>'
```

ECR authorization tokens expire after 12 hours. Recreate `ecr-pull` after each
expiry (and before deploying if the existing token is older):

```bash
REGION=ap-south-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGISTRY="$ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com"
kubectl delete secret ecr-pull -n shoplite --ignore-not-found
kubectl create secret docker-registry ecr-pull -n shoplite \
  --docker-server="$REGISTRY" --docker-username=AWS \
  --docker-password="$(aws ecr get-login-password --region "$REGION")"
```

### Deploy and access

```bash
kubectl apply -f k8s/
kubectl get pods,svc,pvc,networkpolicy -n shoplite
```

The frontend Service is internal (`ClusterIP`). For the Part 2 ingress setup,
follow [ShopLite Kubernetes Part 2](#shoplite-kubernetes-part-2) below. For
local access before installing Traefik, forward the Service to localhost and use
`http://localhost:8080`:

```bash
kubectl port-forward -n shoplite --address 0.0.0.0 svc/frontend 8080:80
```

For a remote machine, create an SSH tunnel to the machine running this
port-forward, then open `http://localhost:8080` in the local browser.

### Tear down

```bash
kubectl delete namespace shoplite
minikube delete -p shoplite
```

`docs/secrets.example.yaml` contains dummy values only; do not apply it for a
real deployment. The checked-in manifests use image tags that must exist in the
configured ECR repositories.

The PostgreSQL StatefulSet is pinned to `shoplite-m02` because Minikube's
three-node default hostpath provisioner stores data on the node where the claim
is first provisioned. This keeps the PVC data available if `postgres-0` is
recreated in this demo profile. For another cluster, use a topology-aware
StorageClass and set the matching node placement for its persistent volume.
The backup CronJob is pinned to `shoplite-m03` because this profile's backup
hostpath volume was provisioned there. Set `backup.nodeName` in
`charts/shoplite/values-local.yaml` and the matching selector in
`k8s/63-backup.yaml` to the node where the claim is provisioned on another
hostpath-based profile.


## ShopLite Kubernetes Part 2

This repository includes MetalLB address-pool objects, a Traefik Ingress,
CPU-based HPAs, an on-demand k6 load generator, and a nightly compressed
Postgres backup CronJob. The checked-in MetalLB range matches this Minikube
profile network; confirm it is free and belongs to your node subnet before applying
`k8s/metallb/pool.yaml`. Traefik runs in its own `traefik` namespace
so the frontend NetworkPolicy only permits its Pods and the in-cluster loadgen.

```bash
minikube start -p shoplite --cni=calico --nodes=3 --kubernetes-version=v1.37.0
minikube addons enable metrics-server -p shoplite
kubectl create namespace metallb-system
kubectl label namespace metallb-system \
  pod-security.kubernetes.io/enforce=privileged \
  pod-security.kubernetes.io/audit=privileged \
  pod-security.kubernetes.io/warn=privileged
helm repo add metallb https://metallb.github.io/metallb
helm upgrade --install metallb metallb/metallb --version 0.16.2 \
  --namespace metallb-system \
  --set speaker.frr.enabled=false --set frrk8s.enabled=false
# Set this pool to free addresses on the node subnet before applying.
kubectl apply -f k8s/metallb/pool.yaml
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm upgrade --install traefik traefik/traefik --version 42.3.0 \
  --namespace traefik --create-namespace --set service.type=LoadBalancer
kubectl apply -f k8s/00-namespace.yaml
# Create shoplite-db and ecr-pull as described above, then:
kubectl apply -f k8s/
kubectl get svc -n traefik traefik
```

Take Traefik's EXTERNAL-IP and map `shoplite.test` to it in the hosts file on
the machine accessing the cluster. If Minikube runs in a VM, the MetalLB
address is reachable on that VM network; use an SSH tunnel when accessing from
your laptop. The Ingress routes only the `shoplite.test/` host/path to frontend.

Metrics and scaling are checked with `kubectl top pods -n shoplite` and
`kubectl get hpa -n shoplite -w`. To run the sample catalog load, edit
`TARGET_URL` in `loadgen-config` (or the manifest before apply), then run:

```bash
kubectl patch configmap loadgen-config -n shoplite --type merge \
  -p '{"data":{"TARGET_URL":"http://frontend/api/catalog/products"}}'
kubectl scale deployment/loadgen --replicas=1 -n shoplite
# Watch HPAs and Pods; stop the generator when finished:
kubectl scale deployment/loadgen --replicas=0 -n shoplite
```

The load generator sends requests through the frontend Service. Its ConfigMap
controls `TARGET_URL`, `CONCURRENCY` (k6 virtual users), and `DURATION`.
Postgres is intentionally not autoscaled: adding identical Pods cannot safely
share one writable database volume or divide one database's writes.

Backups run daily at 02:00 Asia/Karachi and retain the seven newest files on
the separate `db-backups` PVC. To trigger a backup and restore into a separate
database, see `docs/evidence/part2-tests.md`. Never commit real secret values.
The Helm chart is under `charts/shoplite/`. Prepare the namespace and Secrets
separately. If the Kubernetes manifests are already applied, adopt those
resources with:

```bash
helm upgrade --install --take-ownership shoplite ./charts/shoplite \
  -n shoplite -f charts/shoplite/values-local.yaml
helm upgrade shoplite ./charts/shoplite -n shoplite \
  -f charts/shoplite/values-local.yaml --set loadgen.concurrency=120
helm rollback shoplite 1 -n shoplite
```

Run `helm lint charts/shoplite` before installing.
