# Deploy hospital-frontend to Kubernetes

Prereqs:
- Docker & registry
- kubectl configured

Build:
  npm ci
  npm run build

Docker:
  docker build -t <USER>/hospital-frontend:latest .
  docker push <USER>/hospital-frontend:latest

Deploy:
  kubectl apply -f k8s/deployment.yaml
  kubectl apply -f k8s/service.yaml
