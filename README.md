# 🤖 AI-Powered DevOps Assistant Platform

A comprehensive **AI-powered IT Operations (AIOps) platform** designed to automate, monitor, and optimize DevOps workflows through intelligent microservices. This platform integrates AI inference, continuous monitoring, automated deployment, and CI/CD pipelines into a unified system for modern IT infrastructure management.

## 🌟 Features

- **AI-Driven Insights**: Leverage Gemini AI for predictive analytics, anomaly detection, and intelligent recommendations
- **Unified Monitoring**: Real-time metrics collection, storage, and visualization with Prometheus & Grafana
- **Automated Deployment**: Kubernetes-native deployment orchestration with rollback capabilities
- **Smart CI/CD**: GitHub/GitLab integrated pipelines with webhook triggers
- **Microservices Architecture**: Loosely coupled, independently deployable services
- **Enterprise Ready**: Role-based access control, secure API gateway, and production-grade observability

## 🏗️ Architecture

```mermaid
graph TD
    A[API Gateway] --> B[AI Inference Service]
    A --> C[Monitoring Service]
    A --> D[Deployment Service]
    A --> E[CI/CD Service]
    B --> F[(PostgreSQL)]
    C --> F
    C --> G[Prometheus]
    G --> H[Grafana]
    D --> I[Kubernetes Cluster]
    E --> J[GitHub/GitLab]
    style A fill:#f9f,stroke:#333
    style B fill:#bbf,stroke:#333
    style C fill:#bfb,stroke:#333
    style D fill:#fbb,stroke:#333
    style E fill:#ffb,stroke:#333
    style F fill:#dfd,stroke:#333
    style G fill:#ddf,stroke:#333
    style H fill:#fdd,stroke:#333
    style I fill:#fdf,stroke:#333
    style J fill:#efe,stroke:#333
```

## 🔧 Services Overview

| Service | Port | Description | Key Technologies |
|---------|------|-------------|------------------|
| **API Gateway** | 8080 | Entry point for all requests, handles routing, authentication, and load balancing | NGINX/Envoy, JWT Auth |
| **AI Inference Service** | 8081 | Processes data with AI models for predictions and recommendations | Google Gemini AI, Python/FastAPI |
| **Monitoring Service** | 8082 | Collects, stores, and analyzes system metrics and logs | Python, TimescaleDB/Prometheus adapter |
| **Deployment Service** | 8083 | Manages application deployments and infrastructure provisioning | Kubernetes API, Helm, ArgoCD |
| **CI/CD Service** | 8084 | Automates build, test, and deployment pipelines | GitHub/GitLab APIs, Webhook handlers |
| **Prometheus** | 9090 | Time-series database for metrics collection and querying | Prometheus 2.45+ |
| **Grafana** | 3000 | Visualization dashboard and alerting platform | Grafana 10.1+ |
| **PostgreSQL** | 5432 | Relational database for configuration and persistent data | PostgreSQL 15 |

## 🚀 Getting Started

### Prerequisites
- Docker & Docker Compose
- Git
- API Keys (Gemini, GitHub, GitLab - optional for basic functionality)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Shorya06/AI-Powered-DevOps-Assistant-Platform.git
   cd AI-Powered-DevOps-Assistant-Platform
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your API keys and configuration
   ```

3. **Build and start the platform**
   ```bash
   docker compose up --build
   ```

4. **Access the services**
   - API Gateway: http://localhost:8080
   - Grafana Dashboard: http://localhost:3000 (admin/admin)
   - Prometheus: http://localhost:9090
   - Individual services on ports 8081-8084

## 📦 Docker Compose Services

The platform uses Docker Compose to orchestrate all services:

```yaml
services:
  ai-inference-service:
    build: ./services/ai-inference-service
    ports: ["8081:8081"]
    env_file: .env
    environment:
      - GEMINI_API_KEY=${GEMINI_API_KEY}
    depends_on: [postgres]
  
  monitoring-service:
    build: ./services/monitoring-service
    ports: ["8082:8082"]
    env_file: .env
    environment:
      - POSTGRES_HOST=postgres
      - POSTGRES_DB=aiops_monitoring
  
  deployment-service:
    build: ./services/deployment-service
    ports: ["8083:8083"]
    env_file: .env
    environment:
      - KUBERNETES_MASTER_URL=${KUBERNETES_MASTER_URL}
  
  cicd-service:
    build: ./services/cicd-service
    ports: ["8084:8084"]
    env_file: .env
    environment:
      - GITHUB_API_TOKEN=${GITHUB_API_TOKEN}
      - GITLAB_API_TOKEN=${GITLAB_API_TOKEN}
  
  api-gateway:
    build: ./services/api-gateway
    ports: ["8080:8080"]
    env_file: .env
  
  postgres:
    image: postgres:15
    ports: ["5432:5432"]
    env_file: .env
    environment:
      - POSTGRES_DB=aiops_monitoring
      - POSTGRES_USER=aiops
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
  
  prometheus:
    image: prom/prometheus:v2.45.0
    ports: ["9090:9090"]
    volumes:
      - ./infrastructure/monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro
    depends_on:
      - ai-inference-service
      - monitoring-service
      - deployment-service
      - cicd-service
  
  grafana:
    image: grafana/grafana:10.1.1
    ports: ["3000:3000"]
    env_file: .env
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana
      - ./infrastructure/monitoring/grafana:/var/lib/grafana/dashboards:ro
    depends_on:
      - prometheus
```

## 🛠️ Development

### Adding New Services
1. Create a new directory under `services/`
2. Add a Dockerfile with your service implementation
3. Update docker-compose.yml with the new service definition
4. Add required environment variables to .env.example

### Testing Services
```bash
# Test individual service health
curl http://localhost:8081/health
curl http://localhost:8082/metrics
curl http://localhost:8083/status
curl http://localhost:8084/webhook/github
```

## 📊 Monitoring & Observability

### Metrics Collection
All services expose Prometheus-format metrics on `/metrics` endpoint.

### Dashboards
Pre-built Grafana dashboards are available in `infrastructure/monitoring/grafana/`:
- System Overview Dashboard
- AI Inference Performance
- Deployment Pipeline Metrics
- CI/CD Pipeline Health

### Alerting
Configure alerting rules in `infrastructure/monitoring/prometheus.yml`:
```yaml
groups:
- name: aiops-alerts
  rules:
  - alert: HighErrorRate
    expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.1
    for: 2m
    labels:
      severity: critical
    annotations:
      summary: "High error rate detected"
```

## 🔐 Security

- **API Gateway**: JWT-based authentication and rate limiting
- **Service-to-Service**: Mutual TLS (mTLS) communication
- **Secrets Management**: Environment variables and Docker secrets
- **Data Protection**: Encryption at rest for PostgreSQL
- **Audit Logging**: Comprehensive logging for all operations

## 📚 API Documentation

Once the API Gateway is running, access interactive API documentation:
- Swagger UI: http://localhost:8080/docs
- ReDoc: http://localhost:8080/redoc

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Prometheus](https://prometheus.io/) for monitoring and alerting
- [Grafana](https://grafana.com/) for visualization
- [Google Gemini AI](https://ai.google.dev/) for AI capabilities
- [Docker](https://www.docker.com/) for containerization
- [Kubernetes](https://kubernetes.io/) for orchestration

---

**Built with ❤️ for modern DevOps teams**

*Empowering intelligent automation for the future of IT operations*