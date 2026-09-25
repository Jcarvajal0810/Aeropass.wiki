# Volumetry and Capacity

## Assumptions for AeroPass

- **6 airports** in operation.
- **100,000 AeroPass passengers per airport per month**.
- **600,000 passengers processed monthly**.
- Each passenger performs several operations throughout their journey.
- Peak load moments occur around departure and boarding times.

> The project's financial analysis establishes that the operational break-even point is reached
> with approximately **5 airports**; the architecture is sized for the target scenario of 6.

## User volume

| User type | Estimated volume |
|---|---|
| Registered passengers | 1,000,000 |
| Monthly active passengers | 600,000 |
| Normal concurrent users | 200 |
| Peak-hour concurrent users | 1,000 |
| Stress-test concurrent users | 2,000 |

## Operation volume

| Operation | Average | Peak |
|---|---|---|
| Validate identity | 5 TPS | 25 TPS |
| Query flight | 8 TPS | 40 TPS |
| Generate QR | 3 TPS | 20 TPS |
| Validate QR at checkpoint | 5 TPS | 30 TPS |

TPS = transactions per second.

## Data volume

| Entity | Initial volume | Growth |
|---|---|---|
| Passengers | 1,000,000 | 5% monthly |
| Documents | 1,200,000 | 5% monthly |
| Tickets | 600,000/month | Follows passengers |
| Flights | 50,000/month | Follows airlines |
| QR credentials | 600,000/month | Follows validations |

## Load scenarios

### Scenario 1 — Nominal load

Represents normal day-to-day operation. **Load:** 10 TPS for 30 minutes.

**Expected:** p95 latency < 2 s · error rate < 1% · no significant message backlog.

### Scenario 2 — Peak hour

Represents a period with many flights departing simultaneously. **Load:** 50 TPS for 15 minutes.

**Goal:** verify the system can scale and keep response times stable.

### Scenario 3 — Stress

Load is increased beyond expected operation. **Load:** 100 TPS for 10 minutes.

**Question to answer:** at what point does AeroPass start to degrade?

### Scenario 4 — Endurance

Not about extreme load, but confirming the system works well over an extended period.
**Load:** 10–20 TPS for 4 hours.

**Helps detect:** memory leaks, message accumulation, gradual degradation, database connection
issues.

## Acceptance criteria

The test scenarios use an internal p95 latency target of **less than 2 seconds**, stricter than the
business objective of KR A2.4 (p95 ≤ 3 seconds). This margin absorbs operational variance and
guarantees compliance with service-level agreements under real conditions.

| Metric | Target |
|---|---|
| p95 latency | < 2 seconds |
| HTTP 5xx errors | < 1% |
| Availability | ≥ 99.9% |
| Message lag | < 5 seconds |
| CPU | < 80% under nominal operation |
| Transaction loss | 0 |
| Successful QR generation | > 99% |

## Relationship between volumetry and architecture

If 1,000 concurrent users are expected at peak hour, services cannot be designed for 20 users.
Volumetry directly justifies architecture decisions (see [[Architecture]] for how each piece
translates to this repository's real stack):

| Decision | Why | Real piece in this repo |
|---|---|---|
| **Microservices** | Let Identity Service and Access Service scale independently | Domain separation (`domain/`, `services/`) over serverless functions |
| **Asynchronous messaging** (EventBridge + SQS in the reference) | Prevents secondary processes from blocking main operations | **Upstash QStash** (HTTP delivery with retries) |
| **Cache** (ElastiCache in the reference) | Reduces database pressure for frequent reads | **Upstash Redis** (single-use QR, `RedisVerificationProxy`) |
| **Load Balancer** | Distributes requests across instances | Managed by Vercel's serverless platform |
| **Autoscaling** (ECS/Fargate in the reference) | Increases or decreases instances based on demand | Vercel serverless functions (automatic per-invocation scaling) |

This way, volumetry stops being a table of numbers and starts justifying concrete architectural
decisions.

## Real reference measurement

The repository's README defines a concrete issuance-latency target (**SC-002, p95 < 1 s**),
measurable with the included benchmarking tool:

```bash
uv run python -m aeropass.tools.bench_passes --base-url https://<deploy> --tokens tokens.txt
```

This number (p95 < 1 s for pass issuance) is stricter than this page's internal target (p95 < 2 s
overall) because it measures a single hot endpoint (`POST /v1/passes`) rather than the whole system
under mixed load.
