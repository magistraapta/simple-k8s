# Simple K8s - Kubernetes Deployment Guide

This guide will help you deploy your Node.js application to Kubernetes.

## Prerequisites

1. **kubectl** - Kubernetes command-line tool
2. **Docker** - For building and running containers
3. **Kubernetes cluster** - Either local (kind, minikube) or remote

## Quick Start

### Option 1: Automated Deployment (Recommended)

```bash
# Make the script executable
chmod +x deploy-to-k8s.sh

# Run the deployment script
./deploy-to-k8s.sh
```

### Option 2: Manual Deployment

```bash
# Build the Docker image
docker build -t simple-k8s-app:latest .

# If using kind (local development)
kind load docker-image simple-k8s-app:latest

# Apply Kubernetes manifests
kubectl apply -k k8s/
```

## What Gets Created

The deployment creates the following Kubernetes resources:

- **Namespace**: `simple-k8s` - Organizes all resources
- **Deployment**: `simple-k8s-app` - Manages 3 replicas of your app
- **Service**: `simple-k8s-service` - Exposes the app within the cluster
- **Ingress**: `simple-k8s-ingress` - Exposes the app externally (requires nginx-ingress)

## Accessing Your Application

### Local Development (kind/minikube)

```bash
# Port forward the service
kubectl port-forward -n simple-k8s svc/simple-k8s-service 8080:80

# Visit http://localhost:8080
```

### Production/Remote Cluster

The ingress will expose your app at `simple-k8s.local` (you may need to configure DNS or modify the host).

## Useful Commands

```bash
# Check deployment status
kubectl get pods -n simple-k8s

# View application logs
kubectl logs -f -l app=simple-k8s-app -n simple-k8s

# Scale the application
kubectl scale deployment simple-k8s-app --replicas=5 -n simple-k8s

# Check service endpoints
kubectl get endpoints -n simple-k8s

# Delete the deployment
kubectl delete -k k8s/
```

## Configuration

### Environment Variables

The deployment sets `NODE_ENV=production`. You can modify this in `k8s/deployment.yaml`.

### Resource Limits

- **Memory**: 64Mi request, 128Mi limit
- **CPU**: 50m request, 100m limit

### Health Checks

- **Liveness Probe**: Checks `/` endpoint every 10 seconds
- **Readiness Probe**: Checks `/` endpoint every 5 seconds

## Troubleshooting

### Common Issues

1. **Image Pull Error**: Make sure the image is available in your cluster
2. **Service Not Accessible**: Check if pods are running and service selector matches
3. **Ingress Not Working**: Ensure nginx-ingress controller is installed

### Debug Commands

```bash
# Describe resources for detailed info
kubectl describe deployment simple-k8s-app -n simple-k8s
kubectl describe service simple-k8s-service -n simple-k8s
kubectl describe ingress simple-k8s-ingress -n simple-k8s

# Check events
kubectl get events -n simple-k8s --sort-by='.lastTimestamp'
```

## Next Steps

1. **Add ConfigMaps/Secrets** for environment-specific configuration
2. **Set up monitoring** with Prometheus and Grafana
3. **Configure horizontal pod autoscaling** (HPA)
4. **Set up CI/CD pipeline** for automated deployments
5. **Add persistent storage** if your app needs it

## Local Development with kind

If you want to use kind for local development:

```bash
# Install kind
brew install kind  # macOS
# or
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64

# Create cluster
kind create cluster --name simple-k8s

# Set context
kubectl cluster-info --context kind-simple-k8s
```

## Support

For issues or questions, check the Kubernetes documentation or your cluster provider's support resources.
