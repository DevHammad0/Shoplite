# Kubernetes Verification Evidence

Frontend endpoint used: `http://192.168.67.2:30080`.

AWS caller account: `443682449218`; ECR region: `ap-south-1`; registry: `443682449218.dkr.ecr.ap-south-1.amazonaws.com`. `66597db` is the latest pushed tag for catalog, inventory, orders, and frontend; frontend rollback uses the older ECR tag `412c6e5`. Kubernetes pulled the deployed images from ECR using the live `ecr-pull` Secret.

## ECR pull confirmation

```console
$ kubectl get events -n shoplite --sort-by=.lastTimestamp | grep -E 'Successfully pulled image "443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/(frontend|catalog|inventory|orders):(66597db|412c6e5)' | tail -14
6m57s       Normal    Pulled              pod/frontend-6577f8b886-2l688     Successfully pulled image "443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/frontend:66597db" in 3.638s (3.639s including waiting). Image size: 6195251 bytes.
6m5s        Normal    Pulled              pod/catalog-7b68789557-bddn7      Successfully pulled image "443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/catalog:66597db" in 1m0.166s (1m0.166s including waiting). Image size: 50836496 bytes.
5m52s       Normal    Pulled              pod/catalog-6945448f6b-v99nb      Successfully pulled image "443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/catalog:66597db" in 1m5.203s (1m8.833s including waiting). Image size: 50836496 bytes.
5m26s       Normal    Pulled              pod/orders-794574766f-587j5       Successfully pulled image "443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/orders:66597db" in 38.355s (1m38.521s including waiting). Image size: 63872747 bytes.
5m22s       Normal    Pulled              pod/inventory-9f55ff899-4qppx     Successfully pulled image "443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/inventory:66597db" in 4.95s (1m43.468s including waiting). Image size: 7769829 bytes.
5m19s       Normal    Pulled              pod/frontend-65cb6757b5-bsz7v     Successfully pulled image "443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/frontend:66597db" in 2.399s (1m45.866s including waiting). Image size: 6195251 bytes.
5m19s       Normal    Pulled              pod/inventory-6649884bd-zzlg6     Successfully pulled image "443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/inventory:66597db" in 395ms (1m42.234s including waiting). Image size: 7769829 bytes.
5m18s       Normal    Pulled              pod/frontend-6577f8b886-j4768     Successfully pulled image "443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/frontend:66597db" in 428ms (1m30.978s including waiting). Image size: 6195251 bytes.
5m18s       Normal    Pulled              pod/orders-86578db8dd-csjjb       Successfully pulled image "443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/orders:66597db" in 409ms (1m42.634s including waiting). Image size: 63872747 bytes.
4m58s       Normal    Pulled              pod/inventory-6649884bd-zqk6n     Successfully pulled image "443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/inventory:66597db" in 12.769s (12.769s including waiting). Image size: 7769829 bytes.
4m19s       Normal    Pulled              pod/orders-86578db8dd-gw6zn       Successfully pulled image "443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/orders:66597db" in 38.842s (42.552s including waiting). Image size: 63872747 bytes.
2m14s       Normal    Pulled              pod/frontend-664f59cf47-gdtcq     Successfully pulled image "443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/frontend:412c6e5" in 534ms (534ms including waiting). Image size: 6195251 bytes.
2m6s        Normal    Pulled              pod/frontend-664f59cf47-6gxfk     Successfully pulled image "443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/frontend:412c6e5" in 444ms (444ms including waiting). Image size: 6195251 bytes.
```

## Test 1: Cluster resources

```console
$ kubectl get pods,svc,pvc,networkpolicy -n shoplite
NAME                            READY   STATUS    RESTARTS   AGE
pod/catalog-6945448f6b-v98p2    1/1     Running   0          2m48s
pod/catalog-6945448f6b-v99nb    1/1     Running   0          4m7s
pod/frontend-6577f8b886-2l688   1/1     Running   0          4m7s
pod/frontend-6577f8b886-j4768   1/1     Running   0          3m54s
pod/inventory-6649884bd-zqk6n   1/1     Running   0          2m16s
pod/inventory-6649884bd-zzlg6   1/1     Running   0          4m7s
pod/orders-86578db8dd-csjjb     1/1     Running   0          4m7s
pod/orders-86578db8dd-gw6zn     1/1     Running   0          2m6s
pod/postgres-0                  1/1     Running   0          57m

NAME                TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
service/catalog     ClusterIP   10.104.53.181    <none>        3000/TCP       69m
service/frontend    NodePort    10.98.126.154    <none>        80:30080/TCP   69m
service/inventory   ClusterIP   10.111.233.119   <none>        8081/TCP       69m
service/orders      ClusterIP   10.105.113.112   <none>        8082/TCP       69m
service/postgres    ClusterIP   10.96.103.146    <none>        5432/TCP       69m

NAME                                    STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/data-postgres-0   Bound    pvc-720512ee-87bd-4e0f-a753-c3c4c30527e2   1Gi        RWO            standard       <unset>                 69m

NAME                                                      POD-SELECTOR    AGE
networkpolicy.networking.k8s.io/allow-catalog-ingress     app=catalog     69m
networkpolicy.networking.k8s.io/allow-frontend-ingress    app=frontend    69m
networkpolicy.networking.k8s.io/allow-inventory-ingress   app=inventory   69m
networkpolicy.networking.k8s.io/allow-orders-ingress      app=orders      69m
networkpolicy.networking.k8s.io/allow-postgres-ingress    app=postgres    69m
networkpolicy.networking.k8s.io/default-deny-ingress      <none>          69m
networkpolicy.networking.k8s.io/deny-postgres-egress      app=postgres    69m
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
Date: Mon, 30 Nov 2026 18:49:18 GMT
Content-Type: text/html
Content-Length: 393
Last-Modified: Mon, 30 Nov 2026 18:31:54 GMT
Connection: keep-alive
ETag: "6b0dc11a-189"
Accept-Ranges: bytes
```

## Test 3: Catalog product list

```console
$ curl http://192.168.67.2:30080/api/catalog/products
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed

  0      0   0      0   0      0      0      0                              0
100    118 100    118   0      0   1542      0                              0
100    118 100    118   0      0   1537      0                              0
100    118 100    118   0      0   1535      0                              0
[{"id":1,"name":"Keyboard","price":4500},{"id":2,"name":"Mouse","price":1800},{"id":3,"name":"Monitor","price":32000}]
```

## Test 4: Create order and reserve stock

```console
$ curl -i -X POST http://192.168.67.2:30080/api/orders/orders -H 'Content-Type: application/json' -d '{"productId":1,"quantity":2}'
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed

  0      0   0      0   0      0      0      0                              0
100     28   0      0 100     28      0     27   00:01   00:01             27
100    120   0     92 100     28     76     23   00:01   00:01             27
100    120   0     92 100     28     76     23   00:01   00:01             27
100    120   0     92 100     28     76     23   00:01   00:01             27
HTTP/1.1 201
Server: nginx/1.27.5
Date: Mon, 30 Nov 2026 18:49:20 GMT
Content-Type: application/json
Transfer-Encoding: chunked
Connection: keep-alive

{"id":1,"productId":1,"quantity":2,"total":9000.00,"createdAt":"2026-11-30T18:49:20.141199"}
$ curl http://192.168.67.2:30080/api/inventory/stock/1
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed

  0      0   0      0   0      0      0      0                              0
100     30 100     30   0      0   2320      0                              0
100     30 100     30   0      0   2144      0                              0
100     30 100     30   0      0   2071      0                              0
{"productId":1,"quantity":18}
```

## Test 5: Only frontend is NodePort

```console
$ kubectl get svc -A | grep NodePort
shoplite      frontend     NodePort    10.98.126.154    <none>        80:30080/TCP             69m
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
pod "catalog-6945448f6b-v98p2" deleted from shoplite namespace
pod "catalog-6945448f6b-v99nb" deleted from shoplite namespace
$ kubectl wait --for=condition=Ready pod -l app=catalog -n shoplite --timeout=180s
pod/catalog-6945448f6b-swqgq condition met
pod/catalog-6945448f6b-wndd5 condition met
$ curl http://192.168.67.2:30080/api/catalog/products
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed

  0      0   0      0   0      0      0      0                              0
100    118 100    118   0      0   1937      0                              0
100    118 100    118   0      0   1907      0                              0
100    118 100    118   0      0   1905      0                              0
[{"id":1,"name":"Keyboard","price":4500},{"id":2,"name":"Mouse","price":1800},{"id":3,"name":"Monitor","price":32000}]
```

## Test 11: Order persists after PostgreSQL pod deletion

```console
$ kubectl delete pod -n shoplite postgres-0
pod "postgres-0" deleted from shoplite namespace
$ kubectl wait --for=condition=Ready pod/postgres-0 -n shoplite --timeout=180s
pod/postgres-0 condition met
$ curl http://192.168.67.2:30080/api/orders/orders
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed

  0      0   0      0   0      0      0      0                              0
  0      0   0      0   0      0      0      0           00:01              0
100     94   0     94   0      0     81      0           00:01             81
100     94   0     94   0      0     81      0           00:01             81
100     94   0     94   0      0     81      0           00:01             81
[{"id":1,"productId":1,"quantity":2,"total":9000.00,"createdAt":"2026-11-30T18:49:20.141199"}]
```

## Test 12: ECR frontend rollout and rollback

```console
$ kubectl apply -f k8s/30-frontend.yaml
configmap/frontend-nginx unchanged
deployment.apps/frontend configured
service/frontend unchanged
$ kubectl rollout status deploy/frontend -n shoplite --timeout=300s
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
deployment "frontend" successfully rolled out
$ kubectl rollout undo deploy/frontend -n shoplite
Warning: resource deployments/frontend was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.
deployment.apps/frontend rolled back
$ kubectl rollout status deploy/frontend -n shoplite --timeout=300s
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
deployment "frontend" successfully rolled out
$ kubectl get deploy frontend -n shoplite -o jsonpath='{.spec.template.spec.containers[0].image}'
443682449218.dkr.ecr.ap-south-1.amazonaws.com/shoplite/frontend:66597db
$ kubectl get pods,svc,pvc,networkpolicy -n shoplite
NAME                            READY   STATUS    RESTARTS        AGE
pod/catalog-6945448f6b-swqgq    1/1     Running   1 (2m27s ago)   2m37s
pod/catalog-6945448f6b-wndd5    1/1     Running   0               2m37s
pod/frontend-6577f8b886-8gq47   1/1     Running   0               2m
pod/frontend-6577f8b886-qbp27   1/1     Running   0               111s
pod/inventory-6649884bd-zqk6n   1/1     Running   0               5m13s
pod/inventory-6649884bd-zzlg6   1/1     Running   0               7m4s
pod/orders-86578db8dd-csjjb     1/1     Running   0               7m4s
pod/orders-86578db8dd-gw6zn     1/1     Running   0               5m3s
pod/postgres-0                  1/1     Running   0               2m25s

NAME                TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
service/catalog     ClusterIP   10.104.53.181    <none>        3000/TCP       72m
service/frontend    NodePort    10.98.126.154    <none>        80:30080/TCP   72m
service/inventory   ClusterIP   10.111.233.119   <none>        8081/TCP       72m
service/orders      ClusterIP   10.105.113.112   <none>        8082/TCP       72m
service/postgres    ClusterIP   10.96.103.146    <none>        5432/TCP       72m

NAME                                    STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/data-postgres-0   Bound    pvc-720512ee-87bd-4e0f-a753-c3c4c30527e2   1Gi        RWO            standard       <unset>                 72m

NAME                                                      POD-SELECTOR    AGE
networkpolicy.networking.k8s.io/allow-catalog-ingress     app=catalog     72m
networkpolicy.networking.k8s.io/allow-frontend-ingress    app=frontend    72m
networkpolicy.networking.k8s.io/allow-inventory-ingress   app=inventory   72m
networkpolicy.networking.k8s.io/allow-orders-ingress      app=orders      72m
networkpolicy.networking.k8s.io/allow-postgres-ingress    app=postgres    72m
networkpolicy.networking.k8s.io/default-deny-ingress      <none>          72m
networkpolicy.networking.k8s.io/deny-postgres-egress      app=postgres    72m
```

## Browser screenshot

![ShopLite running in Chrome at localhost:8080](shoplite-browser.png)
