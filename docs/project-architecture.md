# Project Architecture

```text
Developer
    │
    ▼
GitHub Repository
    │
    ▼
Argo CD
    │
    ▼
Amazon EKS
    │
    ▼
Kubernetes Deployment
    │
    ▼
Application
```

## Components

* GitHub stores Kubernetes manifests.
* Argo CD watches GitHub for changes.
* Amazon EKS hosts the Kubernetes cluster.
* Kubernetes runs the application pods.
* Docker Hub stores container images.

## Key Features

* GitOps
* Continuous Delivery
* Automated Sync
* Drift Detection
* Self-Healing
