# Architecture Draft

## High-Level Design

User → DNS → Load Balancer / Ingress → Kubernetes Cluster → Services → Database

## Components

### 1. Frontend
- Customer website
- Internal staff portal

### 2. Backend API
- Handles requests
- Connects to database

### 3. IoT Simulation Service
- Simulates HVAC device alerts
- Sends data to backend

### 4. Database
- PostgreSQL

### 5. Infrastructure
- AWS / VPS
- VPC with public and private subnets
- EC2 instances

### 6. Kubernetes
- k3s cluster
- Ingress controller

### 7. CI/CD
- GitHub Actions (main CI)
- Jenkins (secondary CI)
- ArgoCD (CD / GitOps)

### 8. Monitoring
- Prometheus
- Node Exporter
- Grafana

### 9. Security
- Trivy scanning

## Future Additions
- ELK logging stack
- Advanced security tools
