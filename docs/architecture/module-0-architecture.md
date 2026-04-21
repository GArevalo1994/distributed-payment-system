# Module 0 - Architecture & Foundation

## 1) System Architecture

```mermaid
flowchart LR
  Client[Client App] --> GW[api-gateway]
  GW --> AUTH[auth-service]
  GW --> PAY[payment-service]
  GW --> REF[refund-service]

  PAY -->|Outbox Publisher| PS[(Google Pub/Sub)]
  REF -->|Outbox Publisher| PS

  PS --> PROC[payment-processor-service]
  PS --> NOTIF[notification-service]

  PAY --> PAYDB[(PostgreSQL: payment_db)]
  REF --> REFDB[(PostgreSQL: refund_db)]
  AUTH --> AUTHDB[(PostgreSQL: auth_db)]
  PROC --> PROCDB[(PostgreSQL: processor_db)]
  NOTIF --> NOTIFDB[(PostgreSQL: notification_db)]

  PAY -. idempotency cache .-> REDIS[(Redis)]
  PROC -. retry assist / locks .-> REDIS
  REF -. idempotency cache .-> REDIS

  OTEL[OTel Collector] --> PROM[Prometheus]
  PROM --> GRAF[Grafana]
  GW --> OTEL
  AUTH --> OTEL
  PAY --> OTEL
  REF --> OTEL
  PROC --> OTEL
  NOTIF --> OTEL
```

## 2) Payment Flow

```mermaid
sequenceDiagram
  participant C as Client
  participant G as API Gateway
  participant P as Payment Service
  participant DB as payment_db
  participant O as Outbox
  participant PUB as Pub/Sub
  participant PR as Processor Service

  C->>G: POST /payments (Idempotency-Key)
  G->>P: Forward request + JWT + Correlation-ID
  P->>DB: INSERT payment(PENDING)
  P->>O: INSERT PaymentCreated event
  P-->>C: 202 Accepted + paymentId
  P->>PUB: Publish from outbox
  PUB->>PR: PaymentCreated
  PR->>PR: Simulate gateway
  PR->>PUB: PaymentProcessed/PaymentFailed
```

## 3) Idempotency Flow

```mermaid
flowchart TD
  A[Request with Idempotency-Key] --> B{Redis key exists?}
  B -- yes --> C[Return cached response metadata]
  B -- no --> D[Acquire short lock in Redis]
  D --> E{Lock acquired?}
  E -- no --> F[Return 409/202 in-progress]
  E -- yes --> G[Execute transaction in PostgreSQL]
  G --> H[Store idempotency record in DB]
  H --> I[Cache key->result reference in Redis TTL]
  I --> J[Release lock]
  J --> K[Return response]
```

## 4) Retry + DLQ Flow

```mermaid
flowchart TD
  E[Event Consumed] --> P{Processing result}
  P -- Success --> A[ACK]
  P -- Temporary Failure --> R[Publish retry with attempt+nextDelay]
  R --> M{attempt <= max?}
  M -- yes --> Q[Re-queue with exponential backoff]
  M -- no --> D[Publish to DLQ topic]
  P -- Permanent Failure --> D
  D --> O[Ops/Admin endpoint + dashboard visibility]
```

## 5) Event Model Definition

Common envelope (JSON):

- `eventId` (UUID)
- `eventType` (e.g., `payment.created.v1`)
- `eventVersion` (`v1`)
- `occurredAt` (UTC ISO-8601)
- `correlationId`
- `traceId`
- `source` (service name)
- `idempotencyKey` (optional for command-origin events)
- `payload` (typed domain object)
- `metadata` (attempt, tenant, headers subset)

Initial domain events:
- `payment.created.v1`
- `payment.processing.started.v1`
- `payment.completed.v1`
- `payment.failed.temporary.v1`
- `payment.failed.permanent.v1`
- `refund.requested.v1`
- `refund.completed.v1`
- `refund.failed.v1`
- `notification.requested.v1`
- `notification.sent.v1`
- `notification.failed.v1`

## 6) Naming Conventions

- Maven group: `com.acme.payments`
- Service artifact IDs: `<domain>-service` or `api-gateway`
- Package base: `com.acme.payments.<service>`
- Topics: `payments.<entity>.<event>.v1`
- DLQ topics: `<topic>.dlq`
- DB tables: snake_case, singular entity with suffix (`payment`, `payment_outbox`)
- API path versioning: `/api/v1/...`

## 7) Logging Strategy

- JSON logs only in all environments.
- Mandatory fields: `timestamp`, `level`, `service`, `message`, `correlationId`, `traceId`, `spanId`, `eventId`, `paymentId`, `idempotencyKey` (when present).
- Avoid storing PAN/CVV or full card data; tokenize/mask externally supplied data.
- Error logs include stable `errorCode` and exception class.

## 8) Correlation ID Strategy

- Incoming HTTP: gateway enforces `X-Correlation-Id`; generates UUID if absent.
- Propagate via headers to downstream services.
- For Pub/Sub messages, copy to message attributes:
  - `correlationId`
  - `traceparent`/`tracestate`
- MDC bridge ensures logs include correlation + trace data.

## 9) Base Maven Configuration

- Root aggregator POM with central versions.
- Spring Boot dependency management.
- Shared plugin management for compiler/surefire/failsafe.
- Dedicated `libs/bom` module for cross-service dependency alignment.

## 10) Local Development Strategy

- Single command startup (planned in Module 11) using Docker Compose.
- One Postgres instance with separate DBs per service.
- One Redis for cache/coordination/retry assistance.
- Pub/Sub emulator for async flows.
- Profiles:
  - `local`: developer laptop
  - `dev`: GKE dev cluster
- Seed JWT keys + service accounts via `.env`/secrets mount (non-production values).
