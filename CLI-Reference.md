# CLI Reference

Quick terminal commands for this project.

---

## Table of Contents
1. [Web Development](#1-web-development)
2. [Docker](#2-docker)
3. [Minikube](#3-#minikube)
4. [Kubernetes](#4-kubernetes)
5. [Helm](#5-helm)

---

## 1. Web Development
*(Commands for running, building, testing, and managing the web project)*

| Command | Description |
|---------|-------------|
| `pnpm install` | Install project dependencies |
| `pnpm run dev` | Start the development server |

---

## 2. Docker
*(Generic Docker commands, Windows-friendly, interactive login)*

| Command | Description |
|---------|-------------|
| `docker login ghcr.io -u <your-github-username>` | Log in interactively to GitHub Container Registry (enter PAT when prompted) |
| `docker build --no-cache -t <image-name>:<tag> .` | Build Docker image without using cache |
| `docker push <image-name>:<tag>` | Push image to registry |
| `docker pull <image-name>:<tag>` | Pull image from registry |

**Project-specific example:**

Frontend

```bash
# Navigate to Frontend repo
cd frontend

# Build your project image
docker build --no-cache -t ghcr.io/yimwaikei/demo-kubernetes-frontend:demo .

# Push to GitHub Container Registry
docker push ghcr.io/yimwaikei/demo-kubernetes-frontend:demo

# Pull the image
docker pull ghcr.io/yimwaikei/demo-kubernetes-frontend:demo
```

Backend

```bash
# Navigate to Frontend repo
cd backend

# Build your project image
docker build --no-cache -t ghcr.io/yimwaikei/demo-kubernetes-backend:demo .

# Push to GitHub Container Registry
docker push ghcr.io/yimwaikei/demo-kubernetes-backend:demo

# Pull the image
docker pull ghcr.io/yimwaikei/demo-kubernetes-backend:demo
```

---

## 3. Minikube
*(Generic commands for starting and managing your local Kubernetes cluster)*

| Command | Description |
|---------|-------------|
| `minikube start` | Start the local Minikube Kubernetes cluster |
| `minikube tunnel` | Enable access to LoadBalancer and NodePort services from your host machine |
| `minikube service <service-name> -n <namespace>` | Open a service in the browser and show the URL |

**Example: Open Minio web app in namespace `demo`:**

```bash
minikube service minio -n demo
```

---

## 4. Kubernetes
*(Generic commands for interacting with Kubernetes clusters using kubectl)*

| Command | Description |
|---------|-------------|
| `kubectl get pods -A` | List all pods across all namespaces |
| `kubectl describe pod <pod-name> -n <namespace>` | Show detailed info about a pod |
| `kubectl rollout restart deployment <deployment-name> -n <namespace>` | Restart a deployment |
| `kubectl port-forward <pod-name> <local-port>:<pod-port> -n <namespace>` | Forward a pod port to your local machine |
| `kubectl apply -k <directory>` | Apply Kustomize configuration from a directory |
| `kubectl logs <pod-name> -n <namespace>` | View logs from a pod |
| `kubectl logs -f <pod-name> -n <namespace>` | Follow logs in real-time |


**Examples:**

- Apply your project’s Kustomize configuration in the root folder:

```bash
kubectl apply -k .
```

### Setup Github Personal Access Token in kubernetes namespace:
```
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=<your-github-username> \
  --docker-password=<your-PAT> \
  --docker-email=<your-email> \
  -n <your-namespace>
```

---

## 5. Helm
*(Generic commands for managing Kubernetes applications using Helm)*

| Command | Description |
|---------|-------------|
| `helm create <chart-name>` | Scaffold a new Helm chart with default templates |
| `helm install <release-name> <chart> -n <namespace>` | Install a Helm chart into the cluster as a release |
| `helm upgrade <release-name> <chart> -n <namespace>` | Upgrade an existing release with new changes |
| `helm uninstall <release-name> -n <namespace>` | Remove a deployed release from the cluster |