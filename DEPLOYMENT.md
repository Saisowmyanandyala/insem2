# Deploying Online Ticket Booking to Kubernetes

This repository contains a fullstack Online Ticket Booking application (backend + frontend). The `k8s/` directory includes production-oriented manifests (namespace, secrets, mysql, deployments, services, HPA and ingress).

Quick checklist before deploying
- Build and push backend & frontend container images to a container registry (ECR/GCR/ACR/DockerHub). You can use the included GitHub Actions workflow `.github/workflows/cicd.yaml` (set secrets `REGISTRY_HOST`, `REGISTRY_USERNAME`, `REGISTRY_PASSWORD`, and optionally `KUBE_CONFIG_DATA`).
- Update `k8s/01-secrets-config.yaml` to contain correct base64-encoded DB credentials OR use your cloud secret manager.
- Replace image placeholders in `k8s/03-backend-deployment.yaml` and `k8s/04-frontend-deployment.yaml` with your registry image tags (or let the CI workflow tag with commit SHA).

Apply manifests (example):

```powershell
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-secrets-config.yaml
kubectl apply -f k8s/02-mysql-pvc-deployment.yaml
kubectl apply -f k8s/03-backend-deployment.yaml
kubectl apply -f k8s/04-frontend-deployment.yaml
kubectl apply -f k8s/05-backend-hpa.yaml
kubectl apply -f k8s/06-ingress.yaml
```

Verification
- kubectl get pods -n online-ticket
- kubectl get svc -n online-ticket
- kubectl get hpa -n online-ticket

Security & next steps
- Move secrets into a cloud-native secret manager (e.g., Azure Key Vault, AWS Secrets Manager) or use sealed-secrets.
- Add TLS to the Ingress (cert-manager) and set real hostnames.
- Add readiness endpoints in the backend (e.g., Spring Actuator) to make probes accurate.
