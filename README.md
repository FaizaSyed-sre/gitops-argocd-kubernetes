# GitOps ArgoCD Kubernetes Deployment

This project demonstrates GitOps continuous delivery using ArgoCD and Kubernetes.

## Technologies Used

- Kubernetes
- ArgoCD
- Docker Desktop Kubernetes
- GitOps

## Features

- GitOps deployment workflow
- Kubernetes application deployment
- ArgoCD continuous delivery
- Declarative infrastructure

## Commands Used

```bash
kubectl create namespace argocd

kubectl apply -n argocd -f \
https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```