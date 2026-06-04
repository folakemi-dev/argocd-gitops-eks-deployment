# GitOps Continuous Delivery with Argo CD on Amazon EKS

## Overview

This project demonstrates a GitOps-based Continuous Delivery workflow using Amazon EKS, Kubernetes, Argo CD, Docker, and GitHub.

Argo CD continuously monitors a GitHub repository and automatically synchronizes the Kubernetes cluster with the desired state stored in Git.

The project demonstrates:

* GitOps Deployment
* Continuous Delivery
* Automated Synchronization
* Desired State Management
* Drift Detection
* Self-Healing
* Amazon EKS Administration

## Tech Stack

* Amazon EKS
* Kubernetes
* Argo CD
* Docker
* Docker Hub
* GitHub
* eksctl
* kubectl
* AWS CLI

## Workflow

```text
GitHub
   ↓
Argo CD
   ↓
Amazon EKS
   ↓
Application Deployment
```

## Project Highlights

* Deployed applications using Argo CD
* Automated Kubernetes deployments
* Updated applications through Git commits
* Demonstrated drift detection
* Demonstrated self-healing
* Practiced AWS resource cleanup

## Documentation

* Architecture → docs/project-architecture.md
* Troubleshooting → docs/troubleshooting.md
* Cost Control → docs/cost-control.md

## Author
www.github.com/folakemi-dev
Folakemi Oladipupo
