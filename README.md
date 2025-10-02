# Video Processor API - Complete Architecture Documentation

## YouTube Presentation
https://youtu.be/ka0x2kH2jAg?si=WgbUoK8hCTXl3zCp

## 🏗️ System Overview

The Video Processor API is a **distributed microservices architecture** designed for scalable video processing and frame extraction. The system is built using modern cloud-native technologies with a focus on reliability, scalability, and maintainability.

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                            Video Processor API System                            │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│  ┌─────────────┐    ┌──────────────┐    ┌─────────────────┐    ┌──────────────┐ │
│  │   Client    │───▶│ API Gateway  │───▶│ Auth Service    │───▶│  PostgreSQL  │ │
│  │ Applications│    │   (Port 3001)│    │   (Port 3002)   │    │   (Auth DB)  │ │
│  └─────────────┘    └──────────────┘    └─────────────────┘    └──────────────┘ │
│         │                   │                      │                            │
│         │                   │                      └──────────┐                 │
│         │                   │                                 │                 │
│         │                   ▼                                 ▼                 │
│         │            ┌─────────────────┐              ┌─────────────┐           │
│         │            │ Video Processor │              │    Redis    │           │
│         │            │   (Port 3000)   │              │   (Cache)   │           │
│         │            └─────────────────┘              └─────────────┘           │
│         │                   │                                                   │
│         │                   ▼                                                   │
│         │            ┌─────────────────┐                                        │
│         │            │   PostgreSQL    │                                        │
│         │            │  (Video DB)     │                                        │
│         │            └─────────────────┘                                        │
│         │                                                                       │
│         └─────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────────────────┐ │
│  │   RabbitMQ      │    │   Monitoring    │    │      Kubernetes             │ │
│  │  (Message       │    │  - Prometheus   │    │  - Pod Management           │ │
│  │   Queue)        │    │  - Grafana      │    │  - Service Discovery        │ │
│  │  - Port 5672    │    │  - Alerting     │    │  - Load Balancing          │ │
│  │  - Port 15672   │    │                 │    │  - Auto Scaling            │ │
│  └─────────────────┘    └─────────────────┘    └─────────────────────────────┘ │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 📊 Repository Structure

### Core Repositories

| Repository | Purpose | Technology Stack | Port |
|------------|---------|------------------|------|
| **video-processor-api** | Main video processing service | NestJS, TypeScript, FFmpeg | 3000 |
| **video-processor-api-authentication** | User authentication & authorization | NestJS, JWT, bcrypt | 3002 |
| **video-processor-api-gateway** | API Gateway & request routing | NestJS, HTTP Proxy | 3001 |
| **video-processor-api-monitoring** | Observability stack | Prometheus, Grafana | Various |

## 🏛️ Architecture Principles

### 1. Microservices Architecture

**Why Microservices?**
- **Independent Scalability**: Each service can scale based on its specific load patterns
- **Technology Diversity**: Different services can use optimal technology stacks
- **Fault Isolation**: Failures in one service don't cascade to others
- **Team Autonomy**: Clear service boundaries enable independent development teams
- **Deployment Flexibility**: Services can be deployed, updated, and rollback independently

### 2. Clean Architecture Implementation

```
┌─────────────────────────────────────────────────────────────┐
│                     Presentation Layer                      │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │ Controllers │ │   Guards    │ │     Interceptors        │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
├─────────────────────────────────────────────────────────────┤
│                     Application Layer                       │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │  Use Cases  │ │    DTOs     │ │   Service Interfaces    │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
├─────────────────────────────────────────────────────────────┤
│                      Domain Layer                           │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │  Entities   │ │Value Objects│ │  Repository Interfaces  │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
├─────────────────────────────────────────────────────────────┤
│                   Infrastructure Layer                      │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │Repositories │ │   Database  │ │   External Services     │ │
│  │(Prisma ORM) │ │ (PostgreSQL)│ │   (FFmpeg, RabbitMQ)    │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

**Benefits:**
- **Separation of Concerns**: Each layer has a single responsibility
- **Dependency Inversion**: High-level modules don't depend on low-level modules
- **Testability**: Easy unit testing with dependency injection
- **Maintainability**: Changes in infrastructure don't affect business logic

## 🚀 Technology Stack

### Core Technologies

| Component | Technology | Version | Rationale |
|-----------|------------|---------|-----------|
| **Runtime** | Node.js | 18+ | Excellent async I/O performance, large ecosystem |
| **Framework** | NestJS | Latest | Enterprise-grade, TypeScript-first, decorator-based |
| **Language** | TypeScript | Latest | Type safety, better developer experience |
| **Database** | PostgreSQL | 15 | ACID compliance, JSON support, excellent performance |
| **Cache** | Redis | 7 | High-performance in-memory data structure store |
| **Message Queue** | RabbitMQ | 3 | Reliable message delivery, dead letter queues |
| **Container** | Docker | Latest | Consistent deployment environments |
| **Orchestration** | Kubernetes | 1.25+ | Scalability, service discovery, health management |

### Development Tools

| Purpose | Tool | Rationale |
|---------|------|-----------|
| **API Documentation** | Swagger/OpenAPI | Interactive documentation, client generation |
| **Database ORM** | Prisma | Type-safe database access, migrations |
| **Video Processing** | FFmpeg | Industry standard for video manipulation |
| **Testing** | Jest, Cucumber | Unit testing, BDD for business requirements |
| **Code Quality** | ESLint, Prettier | Consistent code style, error prevention |

## 🔐 Security Architecture

### Authentication & Authorization Flow

```
┌─────────────┐    ┌──────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client    │───▶│ API Gateway  │───▶│  Auth Service   │───▶│   PostgreSQL    │
│             │    │              │    │                 │    │   (Users DB)    │
└─────────────┘    └──────────────┘    └─────────────────┘    └─────────────────┘
      │                    │                      │
      │                    │                      ▼
      │                    │              ┌─────────────────┐
      │                    │              │      Redis      │
      │                    │              │  (Session Cache)│
      │                    │              └─────────────────┘
      │                    │
      ▼                    ▼
┌─────────────┐    ┌──────────────┐
│ JWT Tokens  │    │    Forward   │
│ - Access    │    │  X-User-Id   │
│ - Refresh   │    │   Headers    │
└─────────────┘    └──────────────┘
```

### Security Features

1. **JWT Token-Based Authentication**
   - Short-lived access tokens (15 minutes)
   - Long-lived refresh tokens (7 days)
   - Automatic token refresh mechanism

2. **Password Security**
   - bcrypt hashing with salt rounds
   - Password strength validation
   - Secure password reset flows

3. **API Security**
   - Rate limiting with configurable thresholds
   - Input validation using class-validator
   - CORS configuration for cross-origin requests
   - File upload security (type checking, size limits)

4. **Network Security**
   - Kubernetes network policies
   - Service-to-service authentication
   - Secret management with Kubernetes secrets

## 📊 Database Design

### Authentication Service Schema

```sql
-- Users table
CREATE TABLE users (
    id VARCHAR PRIMARY KEY DEFAULT gen_cuid(),
    username VARCHAR UNIQUE NOT NULL,
    email VARCHAR UNIQUE NOT NULL,
    password_hash VARCHAR NOT NULL,
    role user_role DEFAULT 'USER',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_email ON users(email);
```

### Video Processor Service Schema

```sql
-- Video files table
CREATE TABLE video_files (
    id VARCHAR PRIMARY KEY DEFAULT gen_cuid(),
    original_name VARCHAR NOT NULL,
    stored_name VARCHAR NOT NULL,
    extension VARCHAR NOT NULL,
    size_in_bytes INTEGER NOT NULL,
    uploaded_at TIMESTAMP DEFAULT NOW(),
    user_id VARCHAR NOT NULL,
    status video_processing_status DEFAULT 'pending',
    processed_at TIMESTAMP,
    error_message TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Processing results table
CREATE TABLE processing_results (
    id VARCHAR PRIMARY KEY DEFAULT gen_cuid(),
    video_file_id VARCHAR NOT NULL,
    zip_path VARCHAR NOT NULL,
    frame_count INTEGER NOT NULL,
    frame_names TEXT[] NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    FOREIGN KEY (video_file_id) REFERENCES video_files(id) ON DELETE CASCADE
);

-- Performance indexes
CREATE INDEX idx_video_files_user_id ON video_files(user_id);
CREATE INDEX idx_video_files_status ON video_files(status);
CREATE INDEX idx_processing_results_video_file_id ON processing_results(video_file_id);
```

## 🔄 Video Processing Pipeline

### Processing Workflow

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ File Upload │───▶│  Validation │───▶│   Queuing   │───▶│ Processing  │
│             │    │   & Saving  │    │  (RabbitMQ) │    │  (FFmpeg)   │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
                                                                │
┌─────────────┐    ┌─────────────┐    ┌─────────────┐           │
│   Storage   │◀───│ZIP Creation │◀───│Frame Extract│◀──────────┘
│ (File Sys)  │    │             │    │             │
└─────────────┘    └─────────────┘    └─────────────┘
```

### Processing Features

1. **Supported Video Formats**
   - MP4, AVI, MOV, MKV, WMV, FLV, WebM
   - Automatic format detection
   - Format validation before processing

2. **Frame Extraction**
   - 1 Frame Per Second (FPS) extraction
   - PNG format output
   - Configurable extraction rate
   - High-quality frame preservation

3. **Concurrent Processing**
   - Multiple video processing (up to 3 simultaneously)
   - Queue-based workload management
   - Resource allocation optimization
   - Graceful handling of processing failures

4. **Result Management**
   - ZIP file packaging of extracted frames
   - Downloadable result delivery
   - Automatic cleanup policies
   - Processing status tracking

## 📊 API Design

### RESTful API Endpoints

#### Authentication Service
```
POST   /auth/register      - User registration
POST   /auth/login         - User authentication
POST   /auth/refresh       - Token refresh
GET    /auth/verify        - Token verification
GET    /auth/health        - Service health check
```

#### Video Processing Service
```
POST   /api/v1/videos/upload        - Upload multiple videos (queued)
POST   /api/v1/videos/upload-single - Upload single video (immediate)
GET    /api/v1/videos               - List user's videos
GET    /api/v1/videos/:id           - Get video details
GET    /api/v1/videos/download/:filename - Download processed frames
GET    /api/v1/videos/status        - Processing status & queue info
GET    /api/v1/videos/queue/stats   - Detailed queue statistics
GET    /health                      - Service health check
```

#### API Gateway Routes
```
POST   /auth/*             - Proxy to auth service
POST   /videos/*           - Proxy to video processor
GET    /videos/*           - Proxy to video processor
GET    /metrics            - Prometheus metrics
GET    /health             - Gateway health check
```

### API Documentation Features

- **OpenAPI 3.0** specification
- **Interactive Swagger UI**
- **Request/Response examples**
- **Authentication requirements**
- **Error code documentation**
- **Client SDK generation support**

## ☸️ Kubernetes Architecture

### Deployment Strategy

```yaml
# Namespace organization
apiVersion: v1
kind: Namespace
metadata:
  name: video-processor
---
# Service deployment pattern
apiVersion: apps/v1
kind: Deployment
metadata:
  name: service-name
  namespace: video-processor
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  template:
    spec:
      containers:
      - name: app
        image: fabioctetsuo/service-name:latest
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
```

### Kubernetes Features

1. **High Availability**
   - Multiple pod replicas per service
   - Rolling updates with zero downtime
   - Automatic pod restart on failures
   - Health check-based traffic routing

2. **Auto-scaling**
   - Horizontal Pod Autoscaler (HPA)
   - CPU and memory-based scaling
   - Custom metrics scaling support
   - Cluster autoscaler integration

3. **Service Discovery**
   - Kubernetes DNS-based discovery
   - Service-to-service communication
   - Load balancing across pod replicas
   - Network policy enforcement

4. **Storage Management**
   - Persistent Volume Claims (PVCs)
   - StatefulSets for stateful services
   - Volume mounting for file storage
   - Backup and recovery strategies

### Deployment Configuration

#### Resource Allocation
| Service | Min CPU | Max CPU | Min Memory | Max Memory | Replicas |
|---------|---------|---------|------------|------------|----------|
| API Gateway | 250m | 500m | 256Mi | 512Mi | 3-15 |
| Auth Service | 200m | 400m | 256Mi | 512Mi | 2-10 |
| Video Processor | 500m | 1000m | 512Mi | 1Gi | 3-20 |
| Monitoring | 300m | 600m | 512Mi | 1Gi | 2 |

#### Scaling Policies
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: video-processor-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: video-processor
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

## 📈 Monitoring & Observability

### Monitoring Stack Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Monitoring Stack                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐  │
│  │  Services   │───▶│ Prometheus  │───▶│    Grafana      │  │
│  │  (Metrics)  │    │ (Collection)│    │ (Visualization) │  │
│  └─────────────┘    └─────────────┘    └─────────────────┘  │
│         │                   │                    │          │
│         │                   ▼                    ▼          │
│         │            ┌─────────────┐    ┌─────────────────┐  │
│         │            │ AlertManager│    │   Dashboards    │  │
│         │            │ (Alerting)  │    │  - System Metrics│  │
│         │            └─────────────┘    │  - App Metrics   │  │
│         │                               │  - Business KPIs │  │
│         │                               └─────────────────┘  │
│         │                                                   │
│         ▼                                                   │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                Custom Metrics                           │ │
│  │  - HTTP Request Duration & Count                        │ │
│  │  - Queue Depth & Processing Time                        │ │
│  │  - Database Connection Pool Status                      │ │
│  │  - Video Processing Success/Failure Rates               │ │
│  │  - System Resource Utilization                          │ │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### Metrics Categories

#### 1. System Metrics
```typescript
// Node.js Runtime Metrics
nodejs_heap_space_size_total_bytes
nodejs_heap_space_size_used_bytes
nodejs_version_info
process_cpu_user_seconds_total
process_cpu_system_seconds_total
```

#### 2. Application Metrics
```typescript
// HTTP Request Metrics
http_requests_total{method, route, status_code}
http_request_duration_seconds{method, route, status_code}
http_request_summary_seconds{method, route}

// Business Metrics
auth_operations_total{operation, status}
video_processing_total{status, format}
queue_depth_current{queue_name}
active_connections{service}
```

#### 3. Infrastructure Metrics
```typescript
// Kubernetes Metrics
kube_pod_container_resource_requests
kube_pod_container_resource_limits
kube_deployment_status_replicas
kube_service_info

// Database Metrics
postgresql_connections_total
postgresql_query_duration_seconds
redis_connected_clients
```

### Grafana Dashboards

1. **System Overview Dashboard**
   - Service health status
   - Request rates and error rates
   - Resource utilization (CPU, Memory)
   - Network throughput

2. **Application Performance Dashboard**
   - Response time percentiles
   - Throughput metrics
   - Error rate trends
   - Queue processing metrics

3. **Business Metrics Dashboard**
   - User registration/login rates
   - Video processing success rates
   - Processing time distributions
   - User activity patterns

## 🔧 Development Workflow

### Local Development Setup

#### Prerequisites
```bash
# Required software
- Node.js 18+
- Docker & Docker Compose
- Kubernetes (Minikube/Kind)
- PostgreSQL 15
- Redis 7
```

#### Quick Start
```bash
# 1. Clone repositories
git clone <auth-service-repo>
git clone <api-gateway-repo>
git clone <video-processor-repo>
git clone <monitoring-repo>

# 2. Start infrastructure
docker-compose up -d postgres redis rabbitmq

# 3. Install dependencies
cd auth-service && npm install
cd api-gateway && npm install
cd video-processor-api && npm install

# 4. Run database migrations
cd auth-service && npx prisma migrate dev
cd video-processor-api && npx prisma migrate dev

# 5. Start services
cd auth-service && npm run start:dev
cd api-gateway && npm run start:dev
cd video-processor-api && npm run start:dev
```

### Testing Strategy

#### Test Pyramid
```
        ┌─────────────────┐
        │   E2E Tests     │  ← Few, High-level workflow tests
        │   (Cucumber)    │
        └─────────────────┘
              ▲
        ┌─────────────────┐
        │Integration Tests│  ← API endpoint tests
        │   (Supertest)   │
        └─────────────────┘
              ▲
        ┌─────────────────┐
        │   Unit Tests    │  ← Many, Fast, Isolated tests
        │     (Jest)      │
        └─────────────────┘
```

#### Test Categories

1. **Unit Tests** (80%+ coverage)
   - Business logic validation
   - Service method testing
   - Utility function testing
   - Mock dependencies

2. **Integration Tests**
   - API endpoint testing
   - Database integration
   - External service integration
   - Authentication flows

3. **End-to-End Tests**
   - Complete user workflows
   - Cross-service communication
   - Video processing pipelines
   - Error scenario testing

#### Test Commands
```bash
# Unit tests
npm test                    # Run all tests
npm run test:watch         # Watch mode
npm run test:cov           # With coverage

# Integration tests
npm run test:e2e           # API integration tests

# BDD tests
npm run test:bdd           # Behavior-driven development
npm run test:bdd:real      # With real database
```

## 🚀 Deployment Guide

### Container Strategy

#### Multi-stage Docker Build
```dockerfile
# Build stage
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Production stage
FROM node:18-alpine AS production
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nestjs -u 1001
WORKDIR /app
COPY --from=builder --chown=nestjs:nodejs /app/node_modules ./node_modules
COPY --chown=nestjs:nodejs . .
USER nestjs
EXPOSE 3000
CMD ["npm", "run", "start:prod"]
```

### Kubernetes Deployment

#### Production Deployment Steps
```bash
# 1. Build and push images
./scripts/build-and-push.sh

# 2. Deploy to Kubernetes
kubectl apply -f k8s/namespaces/
kubectl apply -f k8s/configmaps/
kubectl apply -f k8s/secrets/
kubectl apply -f k8s/deployments/
kubectl apply -f k8s/services/

# 3. Verify deployment
kubectl get pods -n video-processor
kubectl get services -n video-processor

# 4. Check health
kubectl port-forward svc/api-gateway 3001:3001
curl http://localhost:3001/health
```

#### Deployment Scripts
```bash
# Quick deployment script
#!/bin/bash
./k8s-quick.sh deploy

# Production deployment with monitoring
#!/bin/bash
./deploy-k8s.sh --environment production --monitoring
```

## 📋 Configuration Management

### Environment Variables

#### Authentication Service
```env
# Database
DATABASE_URL=postgresql://user:pass@localhost:5433/auth_db

# JWT Configuration
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# Redis
REDIS_URL=redis://localhost:6379
REDIS_TTL=3600

# API Configuration
PORT=3002
API_PREFIX=auth
CORS_ORIGIN=http://localhost:3001
```

#### Video Processor Service
```env
# Database
DATABASE_URL=postgresql://user:pass@localhost:5434/video_db

# RabbitMQ
RABBITMQ_URL=amqp://admin:admin123@rabbitmq:5672
RABBITMQ_QUEUE_NAME=video_processing_queue

# File Storage
UPLOAD_PATH=/usr/src/app/uploads
OUTPUT_PATH=/usr/src/app/outputs
MAX_FILE_SIZE=100MB

# FFmpeg
FFMPEG_PATH=ffmpeg
FRAME_RATE=1

# Processing
ALLOWED_FORMATS=mp4,avi,mov,mkv,wmv,flv,webm
```

#### API Gateway
```env
# Service URLs
AUTH_SERVICE_URL=http://auth-service:3002
VIDEO_SERVICE_URL=http://video-processor:3000

# Server Configuration
PORT=3001
API_PREFIX=api/v1

# Rate Limiting
THROTTLE_TTL=60000
THROTTLE_LIMIT=10
```

### Kubernetes ConfigMaps & Secrets

#### ConfigMap Example
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: video-processor-config
  namespace: video-processor
data:
  FRAME_RATE: "1"
  MAX_FILE_SIZE: "100MB"
  ALLOWED_FORMATS: "mp4,avi,mov,mkv,wmv,flv,webm"
  API_PREFIX: "api/v1"
```

#### Secret Example
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-credentials
  namespace: video-processor
type: Opaque
data:
  DATABASE_URL: cG9zdGdyZXNxbDovL3VzZXI6cGFzc0Bsb2NhbGhvc3Q6NTQzNC92aWRlb19kYg==
  JWT_SECRET: eW91ci1zZWNyZXQta2V5
```

## 🔍 Troubleshooting Guide

### Common Issues & Solutions

#### 1. Service Communication Issues
```bash
# Check service discovery
kubectl get services -n video-processor
kubectl describe service auth-service -n video-processor

# Verify network connectivity
kubectl exec -it <pod-name> -- nslookup auth-service.video-processor.svc.cluster.local

# Check service logs
kubectl logs -f deployment/auth-service -n video-processor
```

#### 2. Database Connection Problems
```bash
# Check database pod status
kubectl get pods -l app=postgres -n video-processor

# Verify connection string
kubectl exec -it <app-pod> -- env | grep DATABASE_URL

# Test database connection
kubectl exec -it <postgres-pod> -- psql -U user -d database_name
```

#### 3. RabbitMQ Queue Issues
```bash
# Check RabbitMQ management interface
kubectl port-forward svc/rabbitmq 15672:15672

# Inspect queue status
curl -u admin:admin123 http://localhost:15672/api/queues

# Monitor message processing
kubectl logs -f deployment/video-processor -n video-processor | grep "Processing"
```

#### 4. Video Processing Failures
```bash
# Check FFmpeg installation
kubectl exec -it <video-pod> -- ffmpeg -version

# Verify file permissions
kubectl exec -it <video-pod> -- ls -la /usr/src/app/uploads/

# Monitor processing logs
kubectl logs -f deployment/video-processor -n video-processor | grep "ERROR"
```

### Monitoring & Alerting

#### Key Metrics to Monitor
1. **Service Health**: HTTP health check endpoints
2. **Response Times**: 95th percentile response times
3. **Error Rates**: 5xx error percentage
4. **Queue Depth**: RabbitMQ message backlog
5. **Resource Usage**: CPU and memory utilization
6. **Database Performance**: Connection pool usage

#### Alert Thresholds
```yaml
# Example Prometheus alerts
groups:
- name: video-processor-alerts
  rules:
  - alert: HighErrorRate
    expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.1
    for: 2m
    annotations:
      summary: High error rate detected

  - alert: DatabaseConnectionIssues
    expr: postgresql_connections_active / postgresql_connections_max > 0.8
    for: 1m
    annotations:
      summary: Database connection pool nearly exhausted
```

## 🎯 Performance Optimization

### Database Optimization

#### Indexing Strategy
```sql
-- User lookup optimization
CREATE INDEX CONCURRENTLY idx_users_username_hash ON users USING hash(username);
CREATE INDEX CONCURRENTLY idx_users_email_lower ON users(lower(email));

-- Video processing queries
CREATE INDEX CONCURRENTLY idx_video_files_status_created ON video_files(status, created_at);
CREATE INDEX CONCURRENTLY idx_video_files_user_status ON video_files(user_id, status);

-- Queue processing optimization
CREATE INDEX CONCURRENTLY idx_processing_results_created ON processing_results(created_at DESC);
```

#### Connection Pooling
```typescript
// Prisma connection configuration
const prisma = new PrismaClient({
  datasources: {
    db: {
      url: process.env.DATABASE_URL,
    },
  },
  engineType: 'library',
  rejectOnNotFound: false,
  log: ['query', 'info', 'warn', 'error'],
});
```

### Application Performance

#### Caching Strategy
```typescript
// Redis caching for authentication
@Injectable()
export class CacheService {
  constructor(@InjectRedis() private readonly redis: Redis) {}

  async set(key: string, value: any, ttl: number = 3600): Promise<void> {
    await this.redis.setex(key, ttl, JSON.stringify(value));
  }

  async get<T>(key: string): Promise<T | null> {
    const value = await this.redis.get(key);
    return value ? JSON.parse(value) : null;
  }
}
```

#### Async Processing Optimization
```typescript
// Queue processing with concurrency control
@Injectable()
export class VideoProcessorService {
  private readonly concurrencyLimit = 3;
  private activeProcessing = 0;

  async processVideo(videoFile: VideoFile): Promise<void> {
    if (this.activeProcessing >= this.concurrencyLimit) {
      throw new Error('Processing queue full');
    }

    this.activeProcessing++;
    try {
      await this.extractFrames(videoFile);
    } finally {
      this.activeProcessing--;
    }
  }
}
```

### Infrastructure Performance

#### Resource Allocation Tuning
```yaml
# Production resource allocation
resources:
  requests:
    memory: "1Gi"
    cpu: "500m"
  limits:
    memory: "2Gi"
    cpu: "1000m"

# JVM tuning for high-performance workloads
env:
- name: NODE_OPTIONS
  value: "--max-old-space-size=1536"
```

#### Load Balancing Configuration
```yaml
# Service load balancing
apiVersion: v1
kind: Service
metadata:
  name: video-processor
spec:
  selector:
    app: video-processor
  ports:
  - port: 3000
    targetPort: 3000
  sessionAffinity: None  # Round-robin load balancing
```

## 📚 Additional Resources

### Documentation Links
- [NestJS Official Documentation](https://nestjs.com/)
- [Prisma ORM Documentation](https://www.prisma.io/docs)
- [Kubernetes Official Docs](https://kubernetes.io/docs/)
- [Prometheus Monitoring](https://prometheus.io/docs/)
- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)

### Development Resources
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Clean Architecture Principles](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Microservices Patterns](https://microservices.io/patterns/)
- [Kubernetes Best Practices](https://kubernetes.io/docs/concepts/configuration/overview/)

### Tools & Utilities
- [Prisma Studio](https://www.prisma.io/studio) - Database GUI
- [K9s](https://k9scli.io/) - Kubernetes CLI UI
- [Postman Collection](./postman/) - API testing collection
- [VS Code Extensions](./.vscode/extensions.json) - Recommended extensions

## 🤝 Contributing

### Development Guidelines
1. Follow clean architecture principles
2. Write comprehensive tests (80%+ coverage)
3. Document all API changes
4. Use conventional commits
5. Update this documentation for architectural changes

### Code Review Process
1. All changes require peer review
2. Automated tests must pass
3. Security review for auth-related changes
4. Performance impact assessment
5. Documentation updates required

---

**Created by**: fabioctetsuo  
**Version**: 1.0.0  
