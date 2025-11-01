# GitHub Actions Secrets Configuration Guide

This guide walks you through setting up GitHub Actions secrets for the TicketBoard project's CI/CD pipeline.

## Prerequisites

- GitHub account with repository access
- GitHub Personal Access Token (PAT) with appropriate permissions
- Kubernetes cluster with kubectl configured (if deploying to K8s)
- GitHub CLI (optional, for command-line setup)

## Required Secrets

### 1. GHCR_TOKEN (GitHub Container Registry Token)

**Purpose:** Authenticates Docker to push images to GitHub Container Registry (GHCR).

#### Step-by-Step Setup:

1. **Generate Personal Access Token:**
   - Go to GitHub: [https://github.com/settings/tokens](https://github.com/settings/tokens)
   - Click **"Generate new token"** → **"Generate new token (classic)"**
   - Give it a descriptive name: `TicketBoard GHCR Access`
   - Select scopes:
     - ✅ `write:packages` (Upload packages to GitHub Package Registry)
     - ✅ `read:packages` (Download packages from GitHub Package Registry)
     - ✅ `delete:packages` (Delete packages from GitHub Package Registry - optional)
   - Click **"Generate token"**
   - **IMPORTANT:** Copy the token immediately (you won't see it again)

2. **Add to Repository:**
   - Go to your repository: `https://github.com/YOUR_USERNAME/ticketboard`
   - Navigate to **Settings** → **Secrets and variables** → **Actions**
   - Click **"New repository secret"**
   - Name: `GHCR_TOKEN`
   - Value: Paste your Personal Access Token
   - Click **"Add secret"**

#### Alternative: Using Built-in GITHUB_TOKEN

GitHub provides an automatic `GITHUB_TOKEN` for workflows. To use it instead:

```yaml
# In your workflow file
- name: Log in to GHCR
  uses: docker/login-action@v2
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
```

**Note:** `GITHUB_TOKEN` has limited permissions and expires after the workflow run.

---

### 2. KUBECONFIG (Kubernetes Configuration)

**Purpose:** Authenticates kubectl to deploy to your Kubernetes cluster.

#### Step-by-Step Setup:

1. **Locate your kubeconfig file:**
   ```bash
   # Default location
   cat ~/.kube/config
   ```

2. **Encode to Base64:**
   ```bash
   # macOS/Linux
   cat ~/.kube/config | base64
   
   # Or for single-line output (better for copying)
   cat ~/.kube/config | base64 | tr -d '\n'
   ```

3. **Add to Repository:**
   - Go to **Settings** → **Secrets and variables** → **Actions**
   - Click **"New repository secret"**
   - Name: `KUBECONFIG`
   - Value: Paste the base64-encoded kubeconfig
   - Click **"Add secret"**

#### Security Considerations:

⚠️ **IMPORTANT:** Ensure your kubeconfig doesn't contain:
- Long-lived credentials
- Overly permissive access
- Production cluster access (if running in CI)

**Best Practice:** Create a service account with limited permissions:

```bash
# Create service account
kubectl create serviceaccount github-actions -n ticketboard

# Create role with limited permissions
kubectl create role deployer \
  --verb=get,list,watch,create,update,patch,delete \
  --resource=deployments,services,pods -n ticketboard

# Bind role to service account
kubectl create rolebinding github-actions-deployer \
  --role=deployer \
  --serviceaccount=ticketboard:github-actions \
  -n ticketboard

# Get service account token
kubectl create token github-actions -n ticketboard --duration=87600h
```

Then create a minimal kubeconfig with this token.

---

### 3. KUBE_CONTEXT (Kubernetes Context Name) - Optional

**Purpose:** Specifies which Kubernetes context to use when multiple clusters are configured.

#### Step-by-Step Setup:

1. **List available contexts:**
   ```bash
   kubectl config get-contexts
   ```

   Output example:
   ```
   CURRENT   NAME              CLUSTER           AUTHINFO
   *         minikube          minikube          minikube
             prod-cluster      prod-cluster      prod-user
   ```

2. **Add to Repository:**
   - Go to **Settings** → **Secrets and variables** → **Actions**
   - Click **"New repository secret"**
   - Name: `KUBE_CONTEXT`
   - Value: Your context name (e.g., `minikube` or `prod-cluster`)
   - Click **"Add secret"**

---

### 4. DOCKERHUB_USERNAME & DOCKERHUB_TOKEN (Optional)

**Purpose:** If using Docker Hub instead of GHCR.

#### Setup:

1. **Generate Docker Hub Token:**
   - Go to [Docker Hub](https://hub.docker.com/)
   - **Account Settings** → **Security** → **New Access Token**
   - Copy the token

2. **Add to Repository:**
   - Name: `DOCKERHUB_USERNAME` → Value: Your Docker Hub username
   - Name: `DOCKERHUB_TOKEN` → Value: Your Docker Hub token

---

## Using GitHub CLI (Alternative Method)

If you have [GitHub CLI](https://cli.github.com/) installed:

```bash
# Set GHCR_TOKEN
gh secret set GHCR_TOKEN
# Paste your token when prompted

# Set KUBECONFIG (base64 encoded)
cat ~/.kube/config | base64 | gh secret set KUBECONFIG

# Set KUBE_CONTEXT
echo "minikube" | gh secret set KUBE_CONTEXT

# List all secrets
gh secret list
```

---

## Example GitHub Actions Workflow

Create `.github/workflows/ci-cd.yml`:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME_BACKEND: ${{ github.repository }}-backend
  IMAGE_NAME_FRONTEND: ${{ github.repository }}-frontend

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GHCR_TOKEN }}

      - name: Extract metadata (tags, labels) - Backend
        id: meta-backend
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME_BACKEND }}
          tags: |
            type=sha,prefix={{branch}}-
            type=raw,value=latest,enable={{is_default_branch}}

      - name: Build and push Backend
        uses: docker/build-push-action@v5
        with:
          context: ./ticketboard-backend
          push: true
          tags: ${{ steps.meta-backend.outputs.tags }}
          labels: ${{ steps.meta-backend.outputs.labels }}

      - name: Extract metadata (tags, labels) - Frontend
        id: meta-frontend
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME_FRONTEND }}
          tags: |
            type=sha,prefix={{branch}}-
            type=raw,value=latest,enable={{is_default_branch}}

      - name: Build and push Frontend
        uses: docker/build-push-action@v5
        with:
          context: ./ticketboard-frontend
          push: true
          tags: ${{ steps.meta-frontend.outputs.tags }}
          labels: ${{ steps.meta-frontend.outputs.labels }}

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup kubectl
        uses: azure/setup-kubectl@v3

      - name: Configure kubectl
        run: |
          echo "${{ secrets.KUBECONFIG }}" | base64 -d > kubeconfig
          echo "KUBECONFIG=$(pwd)/kubeconfig" >> $GITHUB_ENV

      - name: Set kubectl context
        if: ${{ secrets.KUBE_CONTEXT }}
        run: kubectl config use-context ${{ secrets.KUBE_CONTEXT }}

      - name: Deploy to Kubernetes
        run: |
          # Apply namespace
          kubectl apply -f ticketboard-backend/k8s/namespace.yaml
          
          # Deploy backend
          kubectl apply -f ticketboard-backend/k8s/backend-deployment.yaml
          kubectl apply -f ticketboard-backend/k8s/backend-service.yaml
          
          # Deploy frontend
          kubectl apply -f ticketboard-frontend/k8s/frontend-deployment.yaml
          kubectl apply -f ticketboard-frontend/k8s/frontend-service.yaml
          
          # Wait for rollout
          kubectl rollout status deployment/ticketboard-backend -n ticketboard --timeout=300s
          kubectl rollout status deployment/ticketboard-frontend -n ticketboard --timeout=300s

      - name: Verify deployment
        run: |
          kubectl get pods -n ticketboard
          kubectl get svc -n ticketboard
```

---

## Verification

### Check if secrets are configured:

**Via GitHub Web UI:**
1. Go to repository **Settings**
2. **Secrets and variables** → **Actions**
3. You should see your secrets listed (values are hidden)

**Via GitHub CLI:**
```bash
gh secret list
```

### Test the workflow:

1. **Trigger manually:**
   - Go to **Actions** tab
   - Select your workflow
   - Click **"Run workflow"**

2. **Or push code:**
   ```bash
   git add .
   git commit -m "feat: add CI/CD pipeline"
   git push origin main
   ```

3. **Monitor progress:**
   - Go to **Actions** tab
   - Click on the running workflow
   - Check logs for each step

---

## Troubleshooting

### Error: "Permission denied" when pushing to GHCR

**Solution:** Ensure your PAT has `write:packages` scope and is not expired.

### Error: "Unable to connect to cluster"

**Solution:** 
- Verify KUBECONFIG is correctly base64 encoded
- Check if cluster is accessible from GitHub Actions runners
- Ensure firewall allows GitHub Actions IPs

### Error: "Context not found"

**Solution:** 
- Verify KUBE_CONTEXT name matches exactly
- Or remove context switching if only one cluster is configured

### Images not pulling in Kubernetes

**Solution:**
- Make packages public: Repository → Packages → Package settings → Change visibility
- Or create image pull secret:
  ```bash
  kubectl create secret docker-registry ghcr-secret \
    --docker-server=ghcr.io \
    --docker-username=YOUR_USERNAME \
    --docker-password=YOUR_PAT \
    -n ticketboard
  ```
  
  Then add to deployment:
  ```yaml
  spec:
    imagePullSecrets:
      - name: ghcr-secret
  ```

---

## Security Best Practices

1. ✅ **Use short-lived credentials** when possible
2. ✅ **Apply principle of least privilege** (minimal permissions)
3. ✅ **Rotate secrets regularly** (every 90 days)
4. ✅ **Use environment-specific secrets** (dev, staging, prod)
5. ✅ **Enable secret scanning** in repository settings
6. ✅ **Never commit secrets** to version control
7. ✅ **Use organization secrets** for shared resources
8. ✅ **Monitor secret usage** in Actions logs

---

## Additional Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Container Registry Guide](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [Kubernetes Service Accounts](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)
- [Docker Build Push Action](https://github.com/docker/build-push-action)

---

## Quick Reference

| Secret Name | Required | Purpose | How to Generate |
|-------------|----------|---------|-----------------|
| `GHCR_TOKEN` | Yes | Push images to GHCR | GitHub Settings → Tokens |
| `KUBECONFIG` | Yes* | Deploy to K8s | `cat ~/.kube/config \| base64` |
| `KUBE_CONTEXT` | No | Select K8s context | `kubectl config get-contexts` |

*Required only if deploying to Kubernetes
