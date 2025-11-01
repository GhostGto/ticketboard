# TicketBoard Architecture

## System Architecture Diagram

```mermaid
graph TB
    User[👤 Users/Clients]
    
    subgraph "Kubernetes Cluster"
        subgraph "Namespace: ticketboard"
            FrontLB[LoadBalancer Service<br/>Port 80]
            BackLB[LoadBalancer Service<br/>Port 3000]
            
            subgraph "Frontend Deployment"
                FrontPod1[Frontend Pod 1<br/>React + Nginx<br/>Port 80]
                FrontPod2[Frontend Pod 2<br/>React + Nginx<br/>Port 80]
            end
            
            subgraph "Backend Deployment"
                BackPod1[Backend Pod 1<br/>Node.js + Express<br/>Port 3000<br/>/healthz]
                BackPod2[Backend Pod 2<br/>Node.js + Express<br/>Port 3000<br/>/healthz]
            end
        end
    end
    
    subgraph "Container Registry"
        GHCR[GitHub Container Registry<br/>ghcr.io/ghostgto]
        BackImage[ticketboard-backend:latest]
        FrontImage[ticketboard-frontend:latest]
    end
    
    subgraph "CI/CD"
        GHA[GitHub Actions]
        BuildBack[Build Backend]
        BuildFront[Build Frontend]
        Deploy[Deploy to K8s]
    end
    
    User -->|HTTP/HTTPS| FrontLB
    FrontLB --> FrontPod1
    FrontLB --> FrontPod2
    
    FrontPod1 -->|API Calls| BackLB
    FrontPod2 -->|API Calls| BackLB
    
    BackLB --> BackPod1
    BackLB --> BackPod2
    
    GHA --> BuildBack
    GHA --> BuildFront
    BuildBack -->|Push| BackImage
    BuildFront -->|Push| FrontImage
    
    BackImage --> GHCR
    FrontImage --> GHCR
    
    GHCR -->|Pull| BackPod1
    GHCR -->|Pull| BackPod2
    GHCR -->|Pull| FrontPod1
    GHCR -->|Pull| FrontPod2
    
    Deploy -->|kubectl apply| BackPod1
    Deploy -->|kubectl apply| BackPod2
    Deploy -->|kubectl apply| FrontPod1
    Deploy -->|kubectl apply| FrontPod2

    style User fill:#e1f5ff
    style GHCR fill:#f0f0f0
    style GHA fill:#2088ff
    style FrontLB fill:#90EE90
    style BackLB fill:#90EE90
```

## Component Details

### Frontend Layer

**Technology Stack:**

- React 18.3.1
- Nginx (Alpine-based)
- Multi-stage Docker build

**Responsibilities:**

- User interface for ticket management
- API communication with backend
- Static asset serving via Nginx

**Configuration:**

- Environment Variable: `REACT_APP_API_URL`
- Default: `http://ticketboard-backend.ticketboard.svc.cluster.local:3000`
- Replicas: 2 (High Availability)
- Resource Limits: 250m CPU, 256Mi Memory

### Backend Layer

**Technology Stack:**

- Node.js 20 (Debian Bullseye Slim)
- Express.js 4.21.1
- Body-parser middleware

**Responsibilities:**

- REST API endpoints
- Ticket CRUD operations
- In-memory data storage
- Health check endpoint

**Endpoints:**

- `GET /healthz` - Kubernetes health probes
- `GET /tickets` - Retrieve all tickets
- `POST /tickets` - Create new ticket

**Configuration:**

- Environment Variable: `PORT` (default: 3000)
- Replicas: 2 (High Availability)
- Resource Limits: 500m CPU, 256Mi Memory
- Readiness Probe: HTTP GET /healthz (5s initial, 5s period)
- Liveness Probe: HTTP GET /healthz (10s initial, 10s period)

### Infrastructure Layer

**Kubernetes Resources:**

1. **Namespace:** `ticketboard`
   - Isolated environment for application resources

2. **Services:**
   - Frontend LoadBalancer (Port 80)
   - Backend LoadBalancer (Port 3000)
   - Internal service discovery via DNS

3. **Deployments:**
   - Frontend: 2 replicas
   - Backend: 2 replicas
   - Rolling update strategy

4. **Resource Management:**
   - CPU/Memory requests and limits
   - Horizontal scaling capability

### CI/CD Pipeline

**GitHub Actions Workflow:**

1. **Build Phase:**
   - Checkout code
   - Build Docker images
   - Run tests
   - Tag images (commit SHA, latest)

2. **Push Phase:**
   - Authenticate to GHCR
   - Push images to registry
   - Tag management

3. **Deploy Phase:**
   - Configure kubectl
   - Apply Kubernetes manifests
   - Rolling update deployment
   - Health check verification

**Required Secrets:**

- `GHCR_TOKEN`: GitHub Container Registry authentication
- `KUBECONFIG`: Kubernetes cluster configuration
- `KUBE_CONTEXT`: Target cluster context

## Data Flow

### User Request Flow

1. **Client Request:**
   ```
   User Browser → Frontend LoadBalancer (Port 80)
   ```

2. **Frontend Serving:**
   ```
   LoadBalancer → Frontend Pod (Nginx) → Static React App
   ```

3. **API Request:**
   ```
   React App → Backend Service (ticketboard-backend.ticketboard.svc.cluster.local:3000)
   ```

4. **Backend Processing:**
   ```
   Backend Service → Backend Pod (Express) → In-Memory Data Store
   ```

5. **Response:**
   ```
   Backend Pod → Backend Service → Frontend App → User Browser
   ```

### Deployment Flow

1. **Code Push:**
   ```
   Developer → GitHub Repository
   ```

2. **CI Trigger:**
   ```
   GitHub → GitHub Actions Workflow
   ```

3. **Build & Test:**
   ```
   Workflow → Docker Build → Run Tests
   ```

4. **Registry Push:**
   ```
   Docker Images → GitHub Container Registry (GHCR)
   ```

5. **Kubernetes Deployment:**
   ```
   kubectl apply → K8s API → Rolling Update → New Pods
   ```

6. **Health Verification:**
   ```
   K8s Probes → /healthz endpoint → Ready Status
   ```

## Network Communication

### Internal Service Discovery

Kubernetes DNS provides service discovery:
```
Service Name: ticketboard-backend
Namespace: ticketboard
FQDN: ticketboard-backend.ticketboard.svc.cluster.local
Port: 3000
```

### External Access

- **Frontend:** LoadBalancer exposes port 80 externally
- **Backend:** LoadBalancer exposes port 3000 (can be changed to ClusterIP for internal-only)

## Scalability Considerations

### Horizontal Scaling

Current replica count: 2 per service

Can be scaled using:

```bash
kubectl scale deployment ticketboard-backend --replicas=5 -n ticketboard
kubectl scale deployment ticketboard-frontend --replicas=3 -n ticketboard
```

### Resource Limits

Prevents resource exhaustion:

- Backend: 100m-500m CPU, 128Mi-256Mi Memory
- Frontend: 100m-250m CPU, 128Mi-256Mi Memory

### High Availability

- Multiple replicas provide redundancy
- LoadBalancer distributes traffic
- Rolling updates ensure zero-downtime deployments
- Health probes auto-restart failed pods

## Security Considerations

1. **Container Security:**
   - Minimal base images (alpine, slim)
   - Security updates applied during build
   - Non-root user execution (recommended enhancement)

2. **Network Security:**
   - Service-to-service communication within cluster
   - LoadBalancer for controlled external access
   - Namespace isolation

3. **Secrets Management:**
   - GitHub Secrets for sensitive data
   - Base64 encoded kubeconfig
   - No hardcoded credentials

## Monitoring & Observability

### Health Checks

- **Readiness Probe:** Ensures pod is ready to receive traffic
- **Liveness Probe:** Restarts unhealthy pods
- **Endpoint:** `/healthz` returns 200 OK when healthy

### Recommended Additions

- Prometheus metrics
- Centralized logging (ELK/Loki)
- Distributed tracing (Jaeger)
- APM tools (New Relic, DataDog)

## Future Enhancements

1. **Database Integration:**
   - Replace in-memory storage with PostgreSQL/MongoDB
   - Add persistence layer

2. **API Gateway:**
   - Implement Ingress controller
   - SSL/TLS termination
   - Rate limiting

3. **Authentication:**
   - JWT-based auth
   - OAuth2 integration

4. **Observability:**
   - Structured logging
   - Metrics collection
   - Distributed tracing

5. **Security:**
   - Network policies
   - Pod security policies
   - Secret management (Vault, Sealed Secrets)

6. **Performance:**
   - Redis caching layer
   - CDN for static assets
   - Database connection pooling
