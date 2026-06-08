# Project Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
Argo CD
    |
    v
Amazon EKS
    |
    v
Kubernetes Deployment
    |
    v
Application
```

## Components

- GitHub stores the Kubernetes manifests.
- Argo CD watches GitHub for changes.
- Amazon EKS hosts the Kubernetes cluster.
- Kubernetes runs the application pods and service.
- Docker Hub stores the container image used by the deployment.

## Key Features

- GitOps workflow.
- Continuous delivery from Git.
- Automated sync.
- Drift detection.
- Self-healing.
- Namespace creation through Argo CD sync options.

## Sync Flow

1. A manifest change is committed to GitHub.
2. Argo CD detects the difference between Git and the cluster.
3. Argo CD syncs the desired state to Amazon EKS.
4. Kubernetes updates the deployment.
5. Argo CD reports the app as synced and healthy.
6. If manual drift occurs, Argo CD restores the Git-defined state.
