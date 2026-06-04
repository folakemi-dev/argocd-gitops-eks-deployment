# Cost Control

## Resources Created

* Amazon EKS Cluster
* EC2 Worker Nodes
* AWS Load Balancer
* EBS Volumes
* CloudFormation Stacks

## Cleanup

```bash
kubectl delete -f argocd/application.yaml

kubectl delete namespace gitops-demo

kubectl delete namespace argocd

eksctl delete cluster \
--name argocd-gitops-cluster \
--region us-east-2
```

## Verification

Confirmed removal of:

* EKS Cluster
* EC2 Instances
* Load Balancers
* EBS Volumes
* CloudFormation Stacks

## Key Lesson

Always clean up cloud resources after project completion to avoid unnecessary AWS charges.
