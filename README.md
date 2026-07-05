# GitOps Project

This project was created by me to implement a GitOps-based deployment workflow for Kubernetes applications.

## What is GitOps?
GitOps is a way of managing infrastructure and deployments where Git is the single source of truth. Instead of manually running commands to update a cluster, you just update files in Git — and a tool automatically applies those changes to the cluster.

## Tech Used
- **Kubernetes** – container orchestration platform where the app runs
- **ArgoCD** – watches the Git repo and automatically syncs changes to the cluster
- **Docker Hub** – used to store and pull the container images

## How It Works
1. Docker images for the application are already available on Docker Hub.
2. The Kubernetes manifest (deployment file) in this repo references the image from Docker Hub.
3. ArgoCD watches this Git repository for any changes.
4. When a change is made (e.g., updating the image tag or config), ArgoCD automatically syncs and deploys it to the cluster — no manual `kubectl apply` needed.

## Why I Built This
I wanted hands-on experience with GitOps practices — using Git as the source of truth for deployments and understanding how tools like ArgoCD keep a cluster in sync with a repository. This reflects how many real-world DevOps teams manage deployments today.
