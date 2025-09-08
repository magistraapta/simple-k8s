# Kubernetes Architecture Diagram

## Simple K8s Implementation

```
┌─────────────────────────────────────────────────────────────────┐
│                        Minikube Cluster                        │
│                    Namespace: simple-k8s                      │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                        External Access                         │
│  Port-Forward: localhost:8080 → nginx-service:80              │
│  LoadBalancer: <EXTERNAL-IP> → nginx-service:80               │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    NGINX Proxy Layer                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              nginx-proxy Deployment                     │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │              nginx-proxy Pod                     │   │   │
│  │  │  • Image: nginx:latest                          │   │   │
│  │  │  • Port: 80                                     │   │   │
│  │  │  • Config: nginx-config ConfigMap               │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              nginx-service (LoadBalancer)              │   │
│  │  • Type: LoadBalancer                                  │   │
│  │  • Port: 80 → 80                                       │   │
│  │  • External IP: <pending>                              │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Node.js App Layer                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              simple-k8s-app Deployment                 │   │
│  │  • Replicas: 3                                         │   │
│  │  • Image: simple-k8s-app:latest                        │   │
│  │  • ImagePullPolicy: IfNotPresent                       │   │
│  │                                                         │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │   │
│  │  │    Pod 1    │ │    Pod 2    │ │    Pod 3    │       │   │
│  │  │ • Port: 3000│ │ • Port: 3000│ │ • Port: 3000│       │   │
│  │  │ • Health    │ │ • Health    │ │ • Health    │       │   │
│  │  │   Checks    │ │   Checks    │ │   Checks    │       │   │
│  │  └─────────────┘ └─────────────┘ └─────────────┘       │   │
│  └─────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              simple-k8s-service (ClusterIP)            │   │
│  │  • Type: ClusterIP                                     │   │
│  │  • Port: 80 → targetPort: 3000                        │   │
│  │  • Selector: app=simple-k8s-app                       │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    Request Flow                                │
│  1. Browser → localhost:8080 (port-forward)                   │
│  2. nginx-service:80 → nginx-proxy Pod                        │
│  3. nginx-proxy → simple-k8s-service:80                       │
│  4. simple-k8s-service → Node.js Pod (port 3000)              │
│  5. Response flows back through the same path                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    Key Resources                               │
│  • Namespace: simple-k8s                                      │
│  • ConfigMap: nginx-config (NGINX configuration)              │
│  • Deployment: nginx-proxy (1 replica)                        │
│  • Deployment: simple-k8s-app (3 replicas)                    │
│  • Service: nginx-service (LoadBalancer)                      │
│  • Service: simple-k8s-service (ClusterIP)                    │
│  • Ingress: simple-k8s-ingress (optional, for hostname)       │
└─────────────────────────────────────────────────────────────────┘
```

## Benefits of This Architecture

1. **Load Balancing**: NGINX distributes requests across 3 Node.js pods
2. **High Availability**: If one pod fails, others continue serving
3. **Scalability**: Easy to scale up/down replicas
4. **Proxy Features**: NGINX handles compression, caching, timeouts
5. **Service Discovery**: Kubernetes services handle internal routing
6. **Health Monitoring**: Built-in liveness and readiness probes
7. **Configuration Management**: ConfigMaps for NGINX config
8. **Resource Management**: CPU/Memory limits and requests

## Access Methods

- **Port Forward**: `kubectl port-forward svc/nginx-service 8080:80`
- **LoadBalancer**: `kubectl get svc nginx-service` (get EXTERNAL-IP)
- **Direct App**: `kubectl port-forward svc/simple-k8s-service 3000:80`
