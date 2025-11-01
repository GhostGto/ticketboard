# 🎟️ TicketBoard

A simple full-stack ticket management application demonstrating modern DevOps practices with containerization and Kubernetes deployment.

## 📋 Overview

TicketBoard is a demonstration project showcasing a microservices architecture with:

- **Frontend**: React-based UI for ticket management
- **Backend**: Express.js REST API
- **Infrastructure**: Kubernetes deployment manifests
- **CI/CD**: GitHub Actions for automated builds and deployments

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        Users                            │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│              LoadBalancer (Frontend)                    │
│                   Port: 80                              │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│         TicketBoard Frontend (React + Nginx)            │
│              Replicas: 2                                │
│         Image: ghcr.io/ghostgto/ticketboard-frontend    │
└────────────────────┬────────────────────────────────────┘
                     │
                     │ HTTP Requests
                     ▼
┌─────────────────────────────────────────────────────────┐
│          Kubernetes Service (Backend)                   │
│   ticketboard-backend.ticketboard.svc.cluster.local     │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│       TicketBoard Backend (Node.js + Express)           │
│              Replicas: 2                                │
│         Image: ghcr.io/ghostgto/ticketboard-backend     │
│              Healthcheck: /healthz                      │
└─────────────────────────────────────────────────────────┘
```

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ (for local development)
- Docker (for containerization)
- Kubernetes cluster (for deployment)
- kubectl configured

### Local Development

#### Backend

```bash
cd ticketboard-backend
npm install
npm start
# Server runs on http://localhost:3000
```

#### Frontend

```bash
cd ticketboard-frontend
npm install
npm start
# App runs on http://localhost:3000
```

### Docker Build

#### Backend
```bash
cd ticketboard-backend
docker build -t ticketboard-backend:latest .
docker run -p 3000:3000 ticketboard-backend:latest
```

#### Frontend

```bash
cd ticketboard-frontend
docker build -t ticketboard-frontend:latest .
docker run -p 80:80 ticketboard-frontend:latest
```

## ☸️ Kubernetes Deployment

### Deploy to Kubernetes

```bash
# Create namespace
kubectl apply -f ticketboard-backend/k8s/namespace.yaml

# Deploy backend
kubectl apply -f ticketboard-backend/k8s/backend-deployment.yaml
kubectl apply -f ticketboard-backend/k8s/backend-service.yaml

# Deploy frontend
kubectl apply -f ticketboard-frontend/k8s/frontend-deployment.yaml
kubectl apply -f ticketboard-frontend/k8s/frontend-service.yaml
```

### Verify Deployment

```bash
# Check pods
kubectl get pods -n ticketboard

# Check services
kubectl get svc -n ticketboard

# Get frontend URL (if LoadBalancer)
kubectl get svc ticketboard-frontend -n ticketboard
```

## 🔧 Configuration

### Environment Variables

**Backend:**

- `PORT`: Server port (default: 3000)

**Frontend:**

- `REACT_APP_API_URL`: Backend API URL (default: http://localhost:3000)

## 📦 Container Images

Images are hosted on GitHub Container Registry (GHCR):

- `ghcr.io/ghostgto/ticketboard-backend:latest`
- `ghcr.io/ghostgto/ticketboard-frontend:latest`

## 🔐 GitHub Actions Secrets

To enable CI/CD with GitHub Actions, configure the following secrets in your repository:

### Required Secrets

1. **GHCR_TOKEN** or **GITHUB_TOKEN**
   - Personal Access Token (PAT) with `write:packages` scope
   - Used to push images to GitHub Container Registry
   - Go to: Settings → Developer settings → Personal access tokens → Generate new token

2. **KUBECONFIG** (if deploying to K8s)
   - Base64 encoded kubeconfig file
   - Generate: `cat ~/.kube/config | base64`
   - Used for kubectl authentication

3. **KUBE_CONTEXT** (optional)
   - Kubernetes context name to use
   - Example: `my-cluster-context`

### Setting Secrets

```bash
# In your GitHub repository:
# Settings → Secrets and variables → Actions → New repository secret
```

Or via GitHub CLI:

```bash
gh secret set GHCR_TOKEN
gh secret set KUBECONFIG < <(cat ~/.kube/config | base64)
```

## 🛠️ Tech Stack

### Frontend

- React 18
- Nginx (for production serving)
- Docker (multi-stage build)

### Backend

- Node.js 20
- Express.js
- Docker

### Infrastructure

- Kubernetes
- Docker
- GitHub Container Registry (GHCR)

## 📁 Project Structure

```
ticketboard/
├── README.md
├── ARCHITECTURE.md
├── ticketboard-backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── index.js
│   └── k8s/
│       ├── namespace.yaml
│       ├── backend-deployment.yaml
│       └── backend-service.yaml
└── ticketboard-frontend/
    ├── Dockerfile
    ├── package.json
    ├── src/
    │   ├── App.js
    │   ├── api.js
    │   └── index.js
    └── k8s/
        ├── frontend-deployment.yaml
        └── frontend-service.yaml
```

## 🔄 API Endpoints

### Backend API

- `GET /healthz` - Health check endpoint
- `GET /tickets` - Get all tickets
- `POST /tickets` - Create a new ticket

  ```json
  {
    "title": "Ticket title"
  }
  ```

## 🧪 Testing

```bash
# Backend
cd ticketboard-backend
npm test

# Frontend
cd ticketboard-frontend
npm test
```

## 📝 License

MIT

## 👤 Author

Gustavo Tejeda

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## ⭐ Show your support

Give a ⭐️ if this project helped you!
