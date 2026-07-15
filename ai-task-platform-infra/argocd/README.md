# Argo CD Setup

## 1. Install Argo CD on the cluster

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

## 2. Access the dashboard

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Get the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

Log in at https://localhost:8080 (user: `admin`).

## 3. Register this repo and apply the Application

Update `application.yaml`'s `repoURL` to point at your actual infra repo, then:

```bash
kubectl apply -f application.yaml
```

Argo CD will auto-sync (`automated.prune` + `automated.selfHeal` are enabled in
`application.yaml`), so any commit to the `k8s/` directory in the infra repo is
reflected on the cluster automatically, and manual `kubectl edit` drift is
reverted back to what's in git.

## 4. Screenshot for submission

Once synced, take a screenshot of the Application's "Tree" or "Network" view
showing all resources Healthy/Synced — that's the required Argo CD dashboard
screenshot for the assessment submission.
