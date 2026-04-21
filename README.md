# Distributed Payment System (Module 0 - Architecture & Foundation)

This repository contains a production-style educational distributed payment system built incrementally.

## Technology Baseline

- Java 21
- Spring Boot 3.x
- Maven multi-module
- PostgreSQL (source of truth)
- Redis (idempotency and coordination optimization)
- Google Cloud Pub/Sub
- OpenTelemetry + Prometheus + Grafana
- Docker + Kubernetes (GKE)
- Terraform
- GitHub Actions
- OpenAPI/Swagger per service at `/swagger-ui/index.html`

## Module 0 Scope (Current)

Module 0 establishes architecture and foundational repository structure only.
No business logic or domain implementation is included yet.

## Repository Structure

```text
.
├── docs
│   ├── architecture
│   │   └── module-0-architecture.md
│   └── adr
│       ├── ADR-001-pubsub.md
│       ├── ADR-002-transactional-outbox.md
│       ├── ADR-003-idempotency.md
│       └── ADR-004-observability.md
├── deploy
│   └── local
├── infra
│   ├── k8s
│   └── terraform
├── libs
│   └── bom
├── shared-libs
├── services
│   ├── api-gateway
│   ├── auth-service
│   ├── notification-service
│   ├── payment-processor-service
│   ├── payment-service
│   └── refund-service
└── pom.xml
```

## Architectural Highlights

- Microservices with database-per-service pattern.
- Event-driven integration via Pub/Sub.
- Transactional Outbox for reliable event publishing.
- Idempotency for APIs and consumers.
- Correlation/trace propagation across sync and async boundaries.
- Structured JSON logging and standardized error model.

See detailed architecture and diagrams in `docs/architecture/module-0-architecture.md`.

## Local Development Strategy (Planned)

Local mode will use Docker Compose with:
- PostgreSQL (single container, multiple DBs)
- Redis
- Pub/Sub emulator
- Service containers
- Observability stack (Prometheus + Grafana + OTEL collector)

## Build

```bash
mvn -q -DskipTests package
```

This should validate multi-module structure and parent configuration.
