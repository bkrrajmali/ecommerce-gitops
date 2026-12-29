# ecommerce-gitops

What runs on the EKS cluster `ecommerce-eks`. Argo CD watches `main` and makes the cluster match it.

| Repo | Holds |
|---|---|
| [ecommerce-infra](https://github.com/bkrrajmali/ecommerce-infra) | Terraform: VPC, EKS, RDS, ECR |
| [ecommerce-app](https://github.com/bkrrajmali/ecommerce-app) | The code. Its pipeline builds the images |
| **ecommerce-gitops** (this one) | Kubernetes files and the version that runs |

| Folder | What it is |
|---|---|
| `app/` | The Kubernetes files. `kustomization.yaml` holds the image versions |
| `argocd/application.yaml` | Connects Argo CD to this repo |

## How a new version goes live

1. A push to `main` in `ecommerce-app` builds the images and pushes them to ECR.
2. Its pipeline pushes a branch here, `release-<commit>`, with the new version.
3. You open a pull request from that branch. A second person approves it and you merge.
4. Argo CD sees the change within about 3 minutes and updates the cluster.

To go back, revert the merge with another pull request.

## Set up (once)

**1. Protect `main`.** Settings > Rules > Rulesets, the same as in `ecommerce-infra`: a pull request with 1 approval, the status check `check`, no force pushes, an empty bypass list.

**2. Let the app's pipeline push branches here.** Make a key pair:

```bash
ssh-keygen -t ed25519 -N "" -C "ecommerce-app pipeline" -f gitops-key
```

- `gitops-key.pub`: add it in this repo under Settings > Deploy keys, with write access. It still can't push to `main`.
- `gitops-key`: add it in `ecommerce-app` under Settings > Secrets and variables > Actions > Secrets, as `GITOPS_DEPLOY_KEY`.

Then delete both files from your computer.

**3. Install Argo CD.**

```bash
aws eks update-kubeconfig --region us-east-1 --name ecommerce-eks
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
kubectl wait -n argocd --for=condition=Available deployment --all --timeout=5m
```

**4. Open Argo CD.** Leave the second command running, then open https://localhost:8443 and log in as `admin`. The browser warns about the certificate because Argo CD made its own.

```bash
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath='{.data.password}' | base64 -d; echo
kubectl port-forward -n argocd svc/argocd-server 8443:443
```

**5. Start the app.** This is the step that deploys the shop.

```bash
kubectl apply -f argocd/application.yaml
kubectl get service web -n ecommerce   # the address is under EXTERNAL-IP; open it with http://
```

After the infrastructure is destroyed and built again, repeat steps 3 to 5. The images are deleted too, so run the app's Build workflow first and merge the release it makes.
