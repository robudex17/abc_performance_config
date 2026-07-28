# ABC Performance Config

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![GitOps](https://img.shields.io/badge/GitOps-F05032?style=for-the-badge&logo=git&logoColor=white)

> Kubernetes manifests for the ABC Performance System — watched and synced by ArgoCD as part of a GitOps pipeline.

This is the **config repository** for [abc_performance_system](https://github.com/robudex17/abc_performance_system). It contains all Kubernetes manifests that define the desired state of the application in the cluster.

---

## 🔄 How This Repo Fits Into the Pipeline

```
abc_performance_system (app code)
    │
    │  GitHub Actions (CI)
    │  ├── Builds Docker image
    │  ├── Pushes to DockerHub with commit SHA tag
    │  └── Updates image tag in THIS repo ──────────────────┐
                                                             │
abc_performance_config (this repo) ◄─────────────────────── ┘
    │
    │  ArgoCD watches this repo (CD)
    │  Detects new commit → syncs to cluster
    ▼
Kubernetes Cluster
```

**Key principle:** GitHub Actions never touches the cluster directly. ArgoCD pulls changes from this repo and applies them — keeping cluster credentials inside the cluster where they belong.

---

## 📁 Repository Structure

```
abc_performance_config/
├── backend/
│   ├── configmap.yaml        ← non-sensitive backend env vars
│   ├── deployment.yaml       ← backend pods (image tag auto-updated by CI)
│   ├── service.yaml          ← NodePort service for backend
│   └── example-secret.txt   ← secret template (documentation only)
└── frontend/
    ├── configmap.yaml        ← non-sensitive frontend env vars
    ├── deployment.yaml       ← frontend pods (image tag auto-updated by CI)
    └── service.yaml          ← NodePort service for frontend
```

---

## 🔐 Secrets — Important

Kubernetes Secrets are **never committed to this repo**. The `example-secret.txt` files are documentation templates only — they are `.txt` files intentionally so ArgoCD ignores them.

To apply secrets to the cluster manually:

```bash
# Create secret.yaml locally (never commit this file)
# Use example-secret.txt as a template, fill in real values

kubectl apply -f secret.yaml

# Delete the local file after applying
rm secret.yaml

# Verify secret exists in cluster
kubectl get secret backend-secret
```

---

## ⚙️ ArgoCD Application Config

ArgoCD is configured to watch this repo with the following settings:

| Setting | Value |
|---|---|
| Repository | `https://github.com/robudex17/abc_performance_config` |
| Revision | `HEAD` |
| Path | `.` (root) |
| Cluster | `https://kubernetes.default.svc` |
| Namespace | `default` |
| Sync Policy | Automatic |
| Self Heal | Enabled |
| Prune | Enabled |

---

## 🚀 Manual Deployment (without ArgoCD)

If you want to apply manifests manually:

```bash
# Apply backend
kubectl apply -f backend/configmap.yaml
kubectl apply -f backend/deployment.yaml
kubectl apply -f backend/service.yaml

# Apply frontend
kubectl apply -f frontend/configmap.yaml
kubectl apply -f frontend/deployment.yaml
kubectl apply -f frontend/service.yaml

# Verify
kubectl get pods
kubectl get services
```

---

## 🔗 Related Repository

| Repo | Description |
|---|---|
| [abc_performance_system](https://github.com/robudex17/abc_performance_system) | Application source code, Dockerfiles, GitHub Actions workflows |
| [abc_performance_config](https://github.com/robudex17/abc_performance_config) | Kubernetes manifests (this repo) |

---

## 👤 Author

**Rogmer Bulaclac**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rogmer-bulaclac/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/robudex17)
