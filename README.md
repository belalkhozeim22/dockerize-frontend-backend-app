# SimpleApplication - Full Stack Kubernetes Deployment

This repository contains a dockerized .NET Core Backend and React Frontend, orchestrated with Kubernetes (Minikube/Docker Desktop) and persistent Redis storage.

## 🚀 Architecture Overview
- **Frontend**: React (Vite) served via Nginx.
- **Backend**: .NET 8 Web API.
- **Database**: Redis for page-view tracking.
- **Orchestration**: Kubernetes manifests with Persistent Volume Claims (PVC) for data durability.
- **CI/CD**: GitHub Actions with smart-path triggers for optimized builds.

---

## 🛠 Prerequisites
Before running, ensure you have the following installed:
* [Docker]
* [Minikube]
* [kubectl]

---

## 🏃 Getting Started (Local Setup)

Follow these steps to spin up the entire stack locally.

### 1. Start the Cluster
minikube start

Now build the images:

docker build -t backend:latest ./backend
docker build -t frontend:latest ./frontend

3. Deploy to Kubernetes

Apply all manifests in the k8s/ directory:
kubectl apply -f k8s/

4. Access the Application
minikube service frontend-service

Persistence Verification
The Redis instance is configured with a PersistentVolumeClaim To verify that count persists:

Open the application and refresh the page a few times 

Manually kill the Redis pod:
kubectl delete pod -l app=redis

Watch the pod restart:
kubectl get pods -w

Once the new Redis pod is Running, refresh the app. The count should not reset to zero; it should continue from 6.


CI/CD Pipeline Logic
The GitHub Actions workflow (.github/workflows/main.yml) implements "Smart Triggers":

Backend Changes: Only triggers the build-backend job.

Frontend Changes: Only triggers the build-frontend job.

Global Changes: Triggers both. This is achieved using GitHub Actions paths filtering to optimize resource usage and build time.


Project Structure
/backend: .NET Source & Multi-stage Dockerfile.

/frontend: React Source & Nginx Dockerfile.

/k8s: Kubernetes Deployment, Service, and PVC manifests.

/.github: Pipeline automation.