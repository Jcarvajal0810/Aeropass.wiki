# Architecture

This page documents two deliberately separated levels of architecture:

1. **Reference architecture** — the conceptual target design of the whole AeroPass system
   (multi-service, multi-team), as defined in the project's architecture document.
2. **Implementation architecture** — how it's actually materialized in *this* repository, on a
   serverless stack on Vercel, and the explicit translation between the two.

Keeping both views is intentional: the reference view fixes the vocabulary and patterns that every
project team must follow (including the mobile app and the components out of this repo's scope);
the implementation view is the one actually audited in the code and in pull requests.

## 1. Reference architecture (conceptual)

### Target architectural patterns

| Pattern | Purpose in AeroPass |
|---|---|
| **Microservices** | Strict isolation by business domain: each service operates, scales and fails independently. |
| **Event-Driven** | Asynchronous messaging for processes that don't require a real-time response, protecting checkpoint latency. |
| **API Gateway** | Single entry point for security, session validation and traffic control. |
| **Database-per-Service & Repository** | Each microservice fully owns its own data store, with no shared bottlenecks. |
| **Adapter & Circuit Breaker** | Isolation from external provider failures (airlines, airport systems, biometric provider), preventing cascading failures. |

### Solution layers and components

| Layer | Composed of |
|---|---|
| **Client** | Passenger mobile app (this frontend's repo) + airport operator admin panel (out of scope for the current project). |
| **Access & security** | API gateway: authentication, authorization and rate limiting. |
| **Business services** | Autonomous microservices: Identity, Flights, Access, Integration, Notifications, Audit. |
| **Data** | Relational (transactionality), object storage (sensitive/heavy files), in-memory cache (ultra-fast reads). |

### Reference infrastructure (AWS, `sa-east-1`)

| Block | Reference service | Role |
|---|---|---|
| Edge | Amazon CloudFront + AWS WAF | CDN and L7 filtering of malicious traffic |
| API | Amazon API Gateway + Amazon Cognito | Single REST/HTTPS entry point, JWT authentication |
| Compute | Amazon ECS on AWS Fargate (private VPC) | 5 isolated microservices: Identity, Biometrics, Flights, Passes & QR, Validation |
| Async messaging | Amazon EventBridge + Amazon SQS | Publishing credential events; escalating unresolved cases to a human agent |
| Transactional data | Amazon RDS PostgreSQL (Multi-AZ) | High-availability relational persistence |
| Cache | Amazon ElastiCache Redis | Ultra-fast reads for dynamic QR codes |
| Sensitive data | Amazon S3 (SSE-KMS) | Encrypted biometrics, with dedicated network isolation for the Biometrics microservice (Law 1581) |
| Biometrics | Amazon Rekognition | Facial matching |
| Observability | Amazon CloudWatch + AWS X-Ray | Metrics, logs and distributed traces |

## 2. Implementation architecture (this repository)

The backend team explicitly documented, in the **project constitution**
(`.specify/memory/constitution.md`, Principle I), the translation of the AWS reference architecture
to a **managed serverless stack on Vercel**. Any document written for AWS/Next.js must be
translated to this stack before being used:

| Responsibility | Reference (AWS) | Real implementation |
|---|---|---|
| Language / framework | Next.js (Route Handlers) | **Python 3.11+ with FastAPI** (path operations) |
| Relational database | Amazon RDS / Aurora PostgreSQL | **Neon Postgres** (same model and SQL) |
| Media storage (selfies, documents) | Amazon S3 | **Vercel Blob** |
| Asynchronous messaging | Amazon EventBridge / SQS | **Upstash QStash** (HTTP delivery with retries, point-to-point, not pattern-based pub-sub) |
| Fast cache / single-use QR | Amazon ElastiCache | **Upstash Redis** |
| Authentication | Amazon Cognito | **Clerk**, as a FastAPI dependency/middleware |
| Deployment | AWS Lambda / API Gateway | **Vercel**, Python serverless runtime (`gru1` region) |
| Observability | CloudWatch / X-Ray | **OpenTelemetry + Sentry** — see [[Observability]] |

Rules derived from this translation (constitution, Principle I):

- There is no separate API Gateway: **every FastAPI endpoint applies its own validations**
  (Clerk authentication, authorization, input validation).
- QStash is point-to-point HTTP delivery with retries, **not** pattern-based pub-sub; consumers
  must be idempotent HTTP endpoints.
- Code **cannot assume the process stays alive between requests** (cold starts are expected); no
  business state may live only in process memory.

### Folder structure (hexagonal architecture / ports and adapters)

```
src/aeropass/
├── domain/     pure business rules (states, QR Builder, signing, biometric rules)
├── ports/      abstractions (Protocol) for everything external
├── services/   use cases (verification Facade, pass issuance, outbox…)
├── adapters/   Neon, Blob, Redis, QStash, Clerk, biometric provider + in-memory doubles
└── api/        FastAPI; deps.py is the single composition root
```

```mermaid
flowchart TB
    subgraph Client
        A["Mobile app (Flutter)"]
    end
    subgraph API["api/ — FastAPI"]
        B["REST endpoints /v1/*"]
    end
    subgraph Services["services/ — use cases"]
        C["IdentityVerificationFacade"]
        D["Pass issuance / renewal"]
        E["Event outbox"]
    end
    subgraph Domain["domain/ — pure rules"]
        F["States, QR Builder, Ed25519 signing, biometric rules"]
    end
    subgraph Ports["ports/ — abstractions (Protocol)"]
        G["BiometricProvider, repositories, etc."]
    end
    subgraph Adapters["adapters/"]
        H["Neon · Blob · Redis · QStash · Clerk · biometric provider"]
    end

    A -->|"HTTPS + Bearer token (Clerk)"| B
    B --> C
    B --> D
    B --> E
    C --> F
    D --> F
    C --> G
    D --> G
    G -. implemented by .-> H
```

In practice, this is a **hexagonal architecture (ports and adapters)** within each "logical
microservice": the domain doesn't know about Neon, Blob, Redis, QStash, Clerk or the biometric
provider — it only knows the `Protocol`s defined in `ports/`. Switching from the real biometric
provider (`MxFaceAdapter`) to a simulated one (`MockBiometricAdapter`) doesn't touch a single line
of `domain/` or `services/`.

## 3. Mandatory design patterns (constitution, "Mandatory Design Patterns" section)

| Category | Pattern | Where it applies |
|---|---|---|
| Creational | **Factory / Abstract Factory** | Instantiating provider adapters (`VisionProviderAdapter`, `MockBiometricAdapter`, `AirlineApiAdapter`) without coupling the main service to a concrete implementation. |
| Creational | **Builder** | Step-by-step construction of the `CredencialAcceso` (access credential / QR): passenger, flight, permissions, digital signature, 30–60 s expiration. An invalid or incomplete credential **cannot be constructed**. |
| Creational | **Singleton** | Upstash Redis clients, Neon Postgres pool and Vercel Blob client — one instance per process, never one per request. |
| Structural | **Adapter** | Integration layer with heterogeneous external providers (vision, airlines) that translates their format into the unified domain model (`Tiquete`, `Vuelo`). |
| Structural | **Facade** | `IdentityVerificationFacade.verify_and_create_identity(pasajero, doc, selfie)`, which hides the document → liveness → comparison → identity creation pipeline. |
| Structural | **Proxy** | `RedisVerificationProxy` intercepts the fast verification path before touching Neon Postgres, keeping latency low. |
| Structural | **Decorator** | Wraps the base authorization logic with extra capabilities (metrics, audit, notification) without modifying the base function. |
| Behavioral | **Strategy** | Switching between online validation and contingency/offline mode without touching client code (applies to the checkpoint, documented for the other team). |
| Behavioral | **Observer / Event-driven (QStash)** | The `credencial.emitida` and `validacion.fallida` events are published, and interested parties (audit, escalation) react without direct coupling. Event schemas are versioned. |
| Behavioral | **State** | `CredencialAcceso` lives across the states `EMITIDA`, `ACTIVA`, `CONSUMIDA`, `EXPIRADA`, `REVOCADA`. Invalid transitions (e.g. RN-06) are encapsulated in the state object itself. |
| Behavioral | **Chain of Responsibility** | Verification chain before authorizing: valid token → rate limit → flight not cancelled (RN-07) → valid QR signature → single-use respected (RN-06). Documented for the checkpoint (out of this repo's scope). |

## 4. Non-negotiable principles (SOLID / DRY / resilience / observability)

- **SOLID in services**: every service class has a single responsibility; dependencies are injected
  by abstraction (FastAPI's `Depends` or constructor); adding a provider, state or verification step
  is done by adding new code, not modifying existing code.
- **DRY in business rules**: no rule (credential state transitions, signature validation, QR
  expiration, RN-xx rules) is duplicated in more than one place.
- **Circuit breaker on every unstable external dependency**: biometric vision provider,
  airline/GDS API, QStash — always with an explicit timeout. On repeated failure, the circuit
  opens and the system responds with controlled degradation instead of blocking the request.
- **Observability behind hooks**: see [[Observability]].

## Relationship with the frontend

This backend exposes the API surface consumed by the Flutter mobile app. See
[[API Reference]] for the full contract, and the frontend wiki,
[Backend Integration](https://github.com/mate2000/AeroPass-App/wiki/Backend-Integration),
for how it's consumed from the client.
