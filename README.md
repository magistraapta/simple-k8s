![Diagram](/docs/diagram.png)

# Simple K8s

A minimal Node.js app reverse-proxied by NGINX, runnable with Docker Compose and deployable to a Kubernetes cluster (Minikube).

---

### Project structure

- `sample-app/`: Node.js Express app
  - `Dockerfile`: containerization
  - `index.js`: app entry
  - `templates/`: static html
  - `k8s/`: Kubernetes manifests with Kustomize
- `nginx/nginx.conf`: NGINX reverse proxy config
- `compose.yaml`: Docker Compose for local dev

---

### Prerequisites

- Docker and Docker Compose
- Node.js (optional, only if running locally without Docker)
- kubectl
- Minikube (for local Kubernetes)

---

### Run with Docker Compose

1) Build and start
```bash
docker compose up --build
```

2) Access
- App via NGINX: `http://localhost:80`
- App directly: `http://localhost:3000`

Notes
- NGINX proxies port 80 → `server:3000` (the Node service) per `nginx/nginx.conf`.

---

### Deploy to Kubernetes (Minikube)

#### Option 1: With NGINX Proxy (Recommended)

1) Start Minikube
```bash
minikube start
```

2) Build the Node.js app image inside Minikube
```bash
minikube image build -t simple-k8s-app:latest ./sample-app
# (alternative)
# eval $(minikube docker-env)
# docker build -t simple-k8s-app:latest ./sample-app
```

3) Deploy the Node.js app
```bash
kubectl apply -k sample-app/k8s
kubectl -n simple-k8s rollout status deployment/simple-k8s-app
```

4) Deploy NGINX proxy
```bash
kubectl apply -k nginx/k8s
kubectl -n simple-k8s rollout status deployment/nginx-proxy
```

5) Access the app
- Via NGINX LoadBalancer (external IP):
```bash
kubectl -n simple-k8s get svc nginx-service
# Get EXTERNAL-IP and visit http://<external-ip>
```

- Via port-forward:
```bash
kubectl -n simple-k8s port-forward svc/nginx-service 8080:80
# open http://localhost:8080
```

#### Option 2: Direct Access (without NGINX)

1) Start Minikube
```bash
minikube start
```

2) Build and deploy app
```bash
minikube image build -t simple-k8s-app:latest ./sample-app
kubectl apply -k sample-app/k8s
```

3) Access directly
```bash
kubectl -n simple-k8s port-forward svc/simple-k8s-service 8080:80
# open http://localhost:8080
```

#### Tear down
```bash
kubectl delete -k sample-app/k8s
kubectl delete -k nginx/k8s
minikube stop
```

---

### Key Kubernetes resources

- Namespace: `simple-k8s`
- Deployment: `simple-k8s-app` with `replicas: 3`
- Service: `simple-k8s-service` (ClusterIP, port 80 → targetPort 3000)
- Ingress: `simple-k8s-ingress` (host `simple-k8s.local`)

---

### Troubleshooting

- ImagePullBackOff / ErrImagePull
  - Ensure the image is built in Minikube:
    ```bash
    minikube image build -t simple-k8s-app:latest ./sample-app
    ```
  - Deployment uses `imagePullPolicy: IfNotPresent`.

- Ingress not reachable
  - Confirm ingress addon is enabled: `minikube addons enable ingress`
  - Verify ingress: `kubectl -n simple-k8s get ingress`
  - Hosts entry points to `minikube ip`.

- Verify app health
```bash
kubectl -n simple-k8s get pods -o wide
kubectl -n simple-k8s logs -l app=simple-k8s-app --tail=100
kubectl -n simple-k8s describe deploy/simple-k8s-app
```

---

### Why NGINX in front of Node

- TLS termination, static file performance, compression
- Reverse proxy buffering, timeouts, connection reuse
- Path/host routing, basic security/rate limiting, better logs


