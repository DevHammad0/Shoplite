# Kubernetes Verification Evidence

Frontend endpoint used: `http://192.168.67.2:30080`.

The AWS CLI session expired during initial inspection, so ECR tag existence and an ECR pull token could not be queried. For local runtime verification, the repository’s prebuilt local images were tagged with the two commit SHAs and loaded into the `shoplite` Minikube profile; therefore Test 12 verifies Kubernetes rollout/rollback mechanics against local cached images, not ECR availability.

## Test 1: Cluster resources

```console
$ kubectl get pods,svc,pvc,networkpolicy -n shoplite
NAME                             READY   STATUS    RESTARTS   AGE
pod/catalog-67c89c64f9-mfcdq     1/1     Running   0          8m39s
pod/catalog-67c89c64f9-mvbs7     1/1     Running   0          8m39s
pod/frontend-5446d7f8dc-bdzm5    1/1     Running   0          66s
pod/frontend-5446d7f8dc-vslrm    1/1     Running   0          81s
pod/inventory-7569dfddb5-gdxnp   1/1     Running   0          8m38s
pod/inventory-7569dfddb5-q4fmm   1/1     Running   0          8m38s
pod/orders-85576bdfc9-drr6x      1/1     Running   0          8m38s
pod/orders-85576bdfc9-qwsfb      1/1     Running   0          8m38s
pod/postgres-0                   1/1     Running   0          8m39s

NAME                TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
service/catalog     ClusterIP   10.104.53.181    <none>        3000/TCP       8m39s
service/frontend    NodePort    10.98.126.154    <none>        80:30080/TCP   8m38s
service/inventory   ClusterIP   10.111.233.119   <none>        8081/TCP       8m38s
service/orders      ClusterIP   10.105.113.112   <none>        8082/TCP       8m38s
service/postgres    ClusterIP   10.96.103.146    <none>        5432/TCP       8m39s

NAME                                    STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/data-postgres-0   Bound    pvc-720512ee-87bd-4e0f-a753-c3c4c30527e2   1Gi        RWO            standard       <unset>                 8m39s

NAME                                                      POD-SELECTOR    AGE
networkpolicy.networking.k8s.io/allow-catalog-ingress     app=catalog     8m38s
networkpolicy.networking.k8s.io/allow-frontend-ingress    app=frontend    8m38s
networkpolicy.networking.k8s.io/allow-inventory-ingress   app=inventory   8m38s
networkpolicy.networking.k8s.io/allow-orders-ingress      app=orders      8m38s
networkpolicy.networking.k8s.io/allow-postgres-ingress    app=postgres    8m38s
networkpolicy.networking.k8s.io/default-deny-ingress      <none>          8m38s
networkpolicy.networking.k8s.io/deny-postgres-egress      app=postgres    8m38s
```

## Test 2: Frontend returns HTTP 200

```console
$ curl -I http://192.168.67.2:30080
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed

  0      0   0      0   0      0      0      0                              0
  0    393   0      0   0      0      0      0                              0
  0    393   0      0   0      0      0      0                              0
  0    393   0      0   0      0      0      0                              0
HTTP/1.1 200 OK
Server: nginx/1.27.5
Date: Mon, 30 Nov 2026 17:48:12 GMT
Content-Type: text/html
Content-Length: 393
Last-Modified: Tue, 24 Nov 2026 05:50:29 GMT
Connection: keep-alive
ETag: "6b0525a5-189"
Accept-Ranges: bytes
```

## Test 3: Catalog product list

```console
$ curl http://192.168.67.2:30080/api/catalog/products
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed

  0      0   0      0   0      0      0      0                              0
100    118 100    118   0      0    591      0                              0
100    118 100    118   0      0    591      0                              0
100    118 100    118   0      0    591      0                              0
[{"id":1,"name":"Keyboard","price":4500},{"id":2,"name":"Mouse","price":1800},{"id":3,"name":"Monitor","price":32000}]
```

## Test 4: Create order and reserve stock

```console
$ curl -i -X POST http://192.168.67.2:30080/api/orders/orders -H 'Content-Type: application/json' -d '{"productId":1,"quantity":2}'
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed

  0      0   0      0   0      0      0      0                              0
100     28   0      0 100     28      0     27   00:01   00:01             27
100    120   0     92 100     28     73     22   00:01   00:01             27
100    120   0     92 100     28     73     22   00:01   00:01             27
100    120   0     92 100     28     73     22   00:01   00:01             27
HTTP/1.1 201
Server: nginx/1.27.5
Date: Mon, 30 Nov 2026 17:48:14 GMT
Content-Type: application/json
Transfer-Encoding: chunked
Connection: keep-alive

{"id":1,"productId":1,"quantity":2,"total":9000.00,"createdAt":"2026-11-30T17:48:14.067834"}
$ curl http://192.168.67.2:30080/api/inventory/stock/1
{"productId":1,"quantity":18}
```

## Test 5: Only frontend is NodePort

```console
$ kubectl get svc -A | grep NodePort
shoplite      frontend     NodePort    10.98.126.154    <none>        80:30080/TCP             8m43s
```

## Test 6: Untrusted pod cannot reach catalog

```console
$ kubectl run tmp -n shoplite --rm -i --image=busybox:1.37 --restart=Never -- wget -T 3 -qO- http://catalog:3000/health
All commands and output from this session will be recorded in container logs, including credentials and sensitive information passed through the command prompt.
If you don't see a command prompt, try pressing enter.
wget: download timed out
pod "tmp" deleted from shoplite namespace
pod shoplite/tmp terminated (Error)
[exit code 1]
```

## Test 7: Frontend pod can reach catalog

```console
$ kubectl exec -n shoplite deploy/frontend -- wget -qO- http://catalog:3000/health
Defaulted container "frontend" out of: frontend, wait-for-backends (init)
{"status":"ok"}
```

## Test 8: Frontend pod cannot reach PostgreSQL

```console
$ kubectl exec -n shoplite deploy/frontend -- wget -T 3 -qO- http://postgres:5432
Defaulted container "frontend" out of: frontend, wait-for-backends (init)
wget: download timed out
command terminated with exit code 1
[exit code 1]
```

## Test 9: PostgreSQL cannot reach the internet

```console
$ kubectl exec -n shoplite postgres-0 -- wget -T 5 -qO- https://example.com
wget: bad address 'example.com'
command terminated with exit code 1
[exit code 1]
```

## Test 10: Catalog recovers after pod deletion

```console
$ kubectl delete pod -n shoplite -l app=catalog
pod "catalog-67c89c64f9-mfcdq" deleted from shoplite namespace
pod "catalog-67c89c64f9-mvbs7" deleted from shoplite namespace
$ kubectl wait --for=condition=Ready pod -l app=catalog -n shoplite --timeout=180s
pod/catalog-67c89c64f9-58jbd condition met
pod/catalog-67c89c64f9-bgsvp condition met
$ curl http://192.168.67.2:30080/api/catalog/products
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed

  0      0   0      0   0      0      0      0                              0
100    118 100    118   0      0   3223      0                              0
100    118 100    118   0      0   3216      0                              0
100    118 100    118   0      0   3209      0                              0
[{"id":1,"name":"Keyboard","price":4500},{"id":2,"name":"Mouse","price":1800},{"id":3,"name":"Monitor","price":32000}]
```

## Test 11: Order persists after PostgreSQL pod deletion

```console
pod "postgres-0" deleted from shoplite namespace
$ kubectl wait --for=condition=Ready pod/postgres-0 -n shoplite --timeout=180s
pod/postgres-0 condition met
$ curl http://192.168.67.2:30080/api/orders/orders
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed

  0      0   0      0   0      0      0      0                              0
100     94   0     94   0      0    326      0                              0
100     94   0     94   0      0    326      0                              0
100     94   0     94   0      0    326      0                              0
[{"id":1,"productId":1,"quantity":2,"total":9000.00,"createdAt":"2026-11-30T17:48:14.067834"}]
```

## Test 12: Frontend rollout and rollback

```console
$ kubectl apply -f k8s/30-frontend.yaml
configmap/frontend-nginx unchanged
deployment.apps/frontend configured
service/frontend unchanged
$ kubectl rollout status deploy/frontend -n shoplite --timeout=180s
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 2 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
deployment "frontend" successfully rolled out
$ kubectl rollout undo deploy/frontend -n shoplite
Warning: resource deployments/frontend was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.
deployment.apps/frontend rolled back
$ kubectl rollout status deploy/frontend -n shoplite --timeout=180s
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
deployment "frontend" successfully rolled out
$ kubectl get deploy frontend -n shoplite -o jsonpath='{.spec.template.spec.containers[0].image}'
010044720133.dkr.ecr.ap-southeast-2.amazonaws.com/shoplite/frontend:66597db
$ kubectl get pods,svc,pvc,networkpolicy -n shoplite
NAME                             READY   STATUS    RESTARTS      AGE
pod/catalog-67c89c64f9-58jbd     1/1     Running   0             61s
pod/catalog-67c89c64f9-bgsvp     1/1     Running   1 (50s ago)   60s
pod/frontend-5446d7f8dc-h66qk    1/1     Running   0             9s
pod/frontend-5446d7f8dc-wslbd    1/1     Running   0             16s
pod/inventory-7569dfddb5-gdxnp   1/1     Running   0             10m
pod/inventory-7569dfddb5-q4fmm   1/1     Running   0             10m
pod/orders-85576bdfc9-drr6x      1/1     Running   0             10m
pod/orders-85576bdfc9-qwsfb      1/1     Running   0             10m
pod/postgres-0                   1/1     Running   0             49s

NAME                TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
service/catalog     ClusterIP   10.104.53.181    <none>        3000/TCP       10m
service/frontend    NodePort    10.98.126.154    <none>        80:30080/TCP   10m
service/inventory   ClusterIP   10.111.233.119   <none>        8081/TCP       10m
service/orders      ClusterIP   10.105.113.112   <none>        8082/TCP       10m
service/postgres    ClusterIP   10.96.103.146    <none>        5432/TCP       10m

NAME                                    STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/data-postgres-0   Bound    pvc-720512ee-87bd-4e0f-a753-c3c4c30527e2   1Gi        RWO            standard       <unset>                 10m

NAME                                                      POD-SELECTOR    AGE
networkpolicy.networking.k8s.io/allow-catalog-ingress     app=catalog     10m
networkpolicy.networking.k8s.io/allow-frontend-ingress    app=frontend    10m
networkpolicy.networking.k8s.io/allow-inventory-ingress   app=inventory   10m
networkpolicy.networking.k8s.io/allow-orders-ingress      app=orders      10m
networkpolicy.networking.k8s.io/allow-postgres-ingress    app=postgres    10m
networkpolicy.networking.k8s.io/default-deny-ingress      <none>          10m
networkpolicy.networking.k8s.io/deny-postgres-egress      app=postgres    10m
```
