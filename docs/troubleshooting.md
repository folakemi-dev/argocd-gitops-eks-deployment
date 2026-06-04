# Common Troubleshooting

## Argo CD Pods Not Running

```bash
kubectl get pods -n argocd
```

## Dashboard Access Issues

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open:

```text
https://localhost:8080
```

## Login Issues

Retrieve admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
-o jsonpath="{.data.password}" | base64 -d; echo
```

## Application Not Syncing

Check:

* Repository URL
* Branch Name
* Manifest Path
* Application Status

## Load Balancer Pending

```bash
kubectl get svc -n gitops-demo
```
