# microservices-kubernetes-assessment
Microservices deployment on Kubernetes using Minikube
# Microservices on Kubernetes (Minikube)

Deployment of four Node.js/Express microservices
(source: https://github.com/mohanDevOps-arch/Microservices-Task) on Minikube.

| Service | Port | Routes | K8s Service type |
|---|---|---|---|
| user-service    | 3000 | `/users`, `/health` | ClusterIP |
| product-service | 3001 | `/products`, `/health` | ClusterIP |
| order-service   | 3002 | `GET/POST /orders`, `/health` | ClusterIP |
| gateway-service | 3003 | `/api/users`, `/api/products`, `/api/orders`, `/health` | NodePort 30003 |

The gateway calls the other services by the DNS names `user-service`,
`product-service` and `order-service` (hardcoded in its `app.js`), so the
Kubernetes Service names match them exactly. ClusterIP Services provide
cluster-internal service discovery.

## 1. Minikube setup
```powershell
minikube start --driver=docker --cpus=2 --memory=4096
kubectl get nodes
```

## 2. Build images
The repo has no Dockerfiles, so one was added to each service folder
(node:20-alpine, `npm install --omit=dev`, `CMD ["node","app.js"]`).
Images are built directly into Minikube:
```powershell
git clone https://github.com/mohanDevOps-arch/Microservices-Task.git
minikube image build -t user-service:v1    .\Microservices-Task\Microservices\user-service
minikube image build -t product-service:v1 .\Microservices-Task\Microservices\product-service
minikube image build -t order-service:v1   .\Microservices-Task\Microservices\order-service
minikube image build -t gateway-service:v1 .\Microservices-Task\Microservices\gateway-service
minikube image ls
```

## 3. Deploy
```powershell
kubectl apply -f .\deployments\
kubectl apply -f .\services\
kubectl get pods -o wide
kubectl get svc
kubectl get endpoints
```
All pods should be `1/1 Running` and every Service should list endpoints.

## 4. Test
Port-forward the gateway (keep this window open):
```powershell
kubectl port-forward svc/gateway-service 3003:3003
```
In another window:
```powershell
curl.exe http://localhost:3003/health
curl.exe http://localhost:3003/api/users
curl.exe http://localhost:3003/api/products
curl.exe http://localhost:3003/api/orders
Invoke-RestMethod -Method Post -Uri http://localhost:3003/api/orders -ContentType "application/json" -Body '{"userId":1,"productId":2}'
curl.exe http://localhost:3003/api/orders
```
Inter-service communication by service DNS name, from inside the gateway pod:
```powershell
kubectl logs deploy/gateway-service
kubectl exec deploy/gateway-service -- wget -qO- http://user-service:3000/users
kubectl exec deploy/gateway-service -- wget -qO- http://product-service:3001/products
kubectl exec deploy/gateway-service -- wget -qO- http://order-service:3002/orders
```
Note: order-service runs 1 replica because orders are stored in memory;
with several replicas each pod would hold its own separate list.

## 5. Bonus: Ingress
```powershell
minikube addons enable ingress
kubectl get pods -n ingress-nginx
kubectl apply -f .\ingress\ingress.yaml
kubectl get ingress
```
Add `127.0.0.1 microservices.local` to `C:\Windows\System32\drivers\etc\hosts`
(as Administrator), then run `minikube tunnel` in an Administrator PowerShell
and leave it open:
```powershell
curl.exe http://microservices.local/api/users
curl.exe http://microservices.local/api/products
curl.exe http://microservices.local/api/orders
curl.exe http://microservices.local/health
```
`/api/users|products|orders` are rewritten to `/users|products|orders` for
the backend services; `/` goes to the gateway.

## 6. Troubleshooting
| Symptom | Fix |
|---|---|
| `ErrImagePull` / `ImagePullBackOff` | Build with `minikube image build` so the image exists inside Minikube; check the tag is `v1`. |
| `CrashLoopBackOff` | `kubectl logs <pod> --previous` and check the Dockerfile `CMD`. |
| Pod `0/1 Running` | Readiness probe failing: `kubectl describe pod <pod>`; check `/health` and the port. |
| `curl: (7) Failed to connect` on localhost | The `kubectl port-forward` window is not running, or forwards the wrong service/port. |
| Gateway returns `Error fetching ...` | `kubectl get endpoints`; Service names must be exactly `user-service`, `product-service`, `order-service`. |
| Empty endpoints | Label/selector mismatch (`app: <name>`). |
| Ingress not reachable | Run `minikube tunnel` as Administrator and check the hosts file entry. |
| YAML `found character that cannot start any token` | Stray `@'` lines from a PowerShell here-string; remove them. |
| Reset | `kubectl delete -f .\ingress\ -f .\services\ -f .\deployments\` |

## 7. Screenshots
`screenshots/pods.png`, `screenshots/logs.png`, `screenshots/service-test.png`
'@ | Set-Content -Path .\README.md -Encoding UTF8
