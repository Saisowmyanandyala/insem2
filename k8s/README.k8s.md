# Kubernetes manifests for Online Ticket Booking Fullstack Application

This folder contains Kubernetes manifests to deploy the Online Ticket Booking application in a namespace `online-ticket`.

Files:
- `00-namespace.yaml` - creates `online-ticket` namespace
- `01-secrets-config.yaml` - Secret for DB credentials (base64 placeholders) and ConfigMap
- `02-mysql-pvc-deployment.yaml` - MySQL PVC, Deployment and Service
- `03-backend-deployment.yaml` - Backend Deployment and ClusterIP Service
- `04-frontend-deployment.yaml` - Frontend Deployment and ClusterIP Service
- `05-backend-hpa.yaml` - HPA for backend (CPU based)
- `06-ingress.yaml` - Ingress rules for frontend and API

Quick deploy (replace image placeholders and secrets first):

1. Encode your DB password and username to base64 and update `01-secrets-config.yaml`.
2. Replace `<registry>/online-ticket-backend:latest` and `<registry>/online-ticket-frontend:latest` in the manifests with your images.
3. Apply manifests:

```powershell
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-secrets-config.yaml
kubectl apply -f k8s/02-mysql-pvc-deployment.yaml
kubectl apply -f k8s/03-backend-deployment.yaml
kubectl apply -f k8s/04-frontend-deployment.yaml
kubectl apply -f k8s/05-backend-hpa.yaml
kubectl apply -f k8s/06-ingress.yaml
```

Notes & recommendations:
- Use a private registry (ECR/GCR/ACR/Docker Hub) and CI to build & push images.
- Secure secrets using your cloud provider's secret manager or sealed-secrets.
- Use readiness and liveness probes appropriate to your app endpoints.
- Configure resource requests/limits to fit your cluster SLOs.
