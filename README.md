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
REGION=ap-southeast-2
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

The frontend is the only NodePort service. Open it with
`minikube service frontend -n shoplite -p shoplite`, or forward the service to
localhost and use `http://localhost:8080`:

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
