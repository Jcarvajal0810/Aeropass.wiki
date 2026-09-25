# Observability

This page has two parts: **(1)** the observability platform design defined for the whole AeroPass
project, and **(2)** how it's actually implemented in this backend with Sentry.

Guiding design criterion: **Key Results (KRs) are the observability specification** — every signal
exists because it supports a KR, an operational diagnosis, or a compliance obligation; nothing is
collected by default.

## 1. Observability platform design

Observability is a cross-cutting layer with **four emission planes** and **three consumption
planes**.

### Emission planes

| Plane | What it emits | Why it's indispensable |
|---|---|---|
| **Mobile application** | Technical errors, perceived performance, registration and usage funnel | Only source of passenger behavior and compliance with KR A1.4 |
| **Checkpoint** | Real validation latency, device status, operating mode and result | Only source measuring the experience as it actually happens at the airport, network link included |
| **Services** | Service metrics, distributed traces and structured logs | Allows attributing cause to a degradation observed at the checkpoint |
| **Operation consoles** | Agent activity and lifecycle of escalated cases | Closes the second leg of KR A2.3 |

### Consumption planes

| Audience | Question it answers | Window |
|---|---|---|
| Airport operations | Is the checkpoint working right now? | Real time, per checkpoint |
| Engineering | Are we burning our error budget? Where's the root cause? | Rolling 1 h to 30 days |
| Client and audit | Was what was agreed actually delivered? Can it be proven? | Monthly, over an immutable record |

### Mobile application plane — why broad default capture is incompatible with AeroPass

The registration screens show the ID document, the passenger's photo and biographical data. The
default configuration of commercial monitoring tools (built for mass-consumer apps with no
sensitive data on screen) is incompatible with KR A2.6.

| Aspect | Broad capture | Risk | Recommended configuration |
|---|---|---|---|
| User identification | Association with an identifier and email | Email hosted by a third party outside the country | Only an opaque pseudonym; real identity is resolved server-side, with access control |
| Network metadata | Capturing IP and request details | IP allows location inference | Disabled; if region is needed, it's derived server-side |
| Continuous session recording | 60% session sampling | Records document scanning, facial capture and biographical data | Disabled across the entire identity and credential flow |
| Recording on error | 100% of failed sessions | An error can occur on the document screen | Kept at 100%, with mandatory masking and discarded if document patterns are detected |
| Action breadcrumbs | Many breadcrumb points with free-form content | Tends to accumulate field values | Allowlist: only named events, never form values |
| Automatic attachments | Screenshot and view hierarchy on error | Equivalent to a photo of the document on failure | Disabled without exception |

Two additional conditions for any external monitoring provider: it must be contractually bound as a
data processor (with international transfer clauses), and it must allow deleting a subject's data
within the timeframe committed under KR A2.6.

> This table is the one directly implemented by the frontend mobile app (Sentry Session Replay with
> masking) — see the frontend wiki, **Observability** page.

### Checkpoint plane

| Signal | Definition | Use |
|---|---|---|
| Checkpoint latency | Time between the scan and the decision shown to the agent | Literal SLI for KR A2.4 |
| Operating mode | Online validation or local contingency | Quantifies KR A2.5 |
| Clock drift | Difference between the reader's clock and the time reference | With 30–60 s tokens, a drift of a few seconds causes misdiagnosed mass rejection |
| Key set age | Time since the last update of verification material | A reader with expired keys rejects every valid credential |
| Local buffer depth | Events pending deferred delivery | Indicates the real duration of a disconnection |
| Capture quality | Retry rate for reading/facial capture | Distinguishes a system failure from a hardware/lighting problem |

*(This plane corresponds to the "checkpoint" component, out of this repository's scope — see
[[Architecture]] → scope.)*

### Services plane

| Signal | Treatment | Criteria |
|---|---|---|
| Traces | Context propagated from the reader to the database, correlation ID per validation | 100% sampling on the validation path; 5–10% elsewhere |
| Metrics | Emitted embedded in the log stream | Allowed dimensions: airport, checkpoint, airline, device model, version — **never** passenger identifiers |
| Operational logs | Structured JSON, with correlation ID | Short retention; debugging purpose, not evidentiary |
| Audit log | Independent stream, hash-chained, immutable storage | Supports KR A2.7 |

### Business telemetry: canonical events

A small set of versioned events, emitted once per relevant fact, from which every metric is
derived. **Facts** are instrumented, not indicators directly.

| Event | What it represents | Key fields |
|---|---|---|
| `validacion.v1` | Every attempt at a checkpoint | `aeropuerto` (airport), `checkpoint`, `resultado` (approved/rejected/escalated), `motivo` (reason), `modo` (mode), `bandaConfianza` (confidence band), `latenciaMs`, `sub` (pseudonym) |
| `registro.v1` | One event per onboarding step | `paso` (step), `estado` (started/completed/abandoned/failed), `duracionMs`, `sub` |
| `credencial.v1` | Credential lifecycle | `accion` (issued/rotated/expired/revoked/reused), `vueloRef`, `sub` |
| `caso.v1` | Agent escalation case lifecycle | `accion` (opened/assigned/resolved/closed), `motivo`, `duracionMs` |

None of them carry name, document number, email, image or biometric template. The `bandaConfianza`
field deliberately replaces the raw facial-comparison score: it allows monitoring the distribution
without storing an individual measurement of a biometric feature.

### Derived metrics and KR traceability

| Metric | Source | KR |
|---|---|---|
| Validation volume | `validacion.v1` | A4.1 |
| Self-service rate | `validacion.v1` | A1.2 |
| False rejection rate | `validacion.v1` + `caso.v1` | A2.3 |
| Escalation time (p95) | `caso.v1` | A2.3 |
| Checkpoint latency (p95/p99) | `validacion.v1` | A2.4 |
| Contingency rate | `validacion.v1` | A2.5 |
| Propagation delay | `credencial.v1` + flight events | A3.5 |
| Registration time and abandonment | `registro.v1` | A1.4 |
| Usage recurrence | `credencial.v1` | A1.3 |
| Cost per validation | tagged costs + `validacion.v1` | A4.3 |

### Platform component selection

| Function | Chosen tool | Criterion |
|---|---|---|
| Mobile app errors and performance | **Sentry** | Best native-crash/UI-freeze capture, with client- and server-side masking |
| Instrumentation | OpenTelemetry (companion component) | Single model for services and readers; replaceable backend |
| Metrics, traces, logs | Grafana Cloud (native OTel ingestion) | Pay-per-use, sufficient free tier, alerting and on-call included |
| Checkpoint telemetry | Same metrics backend, via OTel | Readers aren't cloud components |
| Registration/usage funnel | Custom events to object storage | Avoids adding an external data processor |
| Auditable log | Object storage with write-lock | No commercial platform offers verifiable immutability (KR A2.7) |
| Synthetic monitoring | Probes + own physical canary | Low cost, direct control over the airport link |
| On-call and alerting | Metrics provider's shift module | Included, no additional contract |

Sizing criteria: low target volume (~3,300 validations/day per airport, see
[[Volumetry and Capacity]]) and a small team (7.5 FTE, a single DevOps position) — both rule out
self-hosting an observability stack and favor pay-per-consumption over pay-per-instance pricing.

## 2. Real implementation in this backend (Sentry)

> Full spec: `specs/002-observabilidad-sentry/`

The backend implements the design's "Services" plane **directly with Sentry**, instead of
OpenTelemetry + Grafana Cloud. This is a documented architecture decision — see [[ADRs]] —
justified because the business code's hooks are provider-agnostic: moving to OpenTelemetry later
would only require replacing the sink, without touching domain or services.

Errors, traces, audit logs and business metrics go to the `aeropass-back` Sentry project.
**Without `SENTRY_DSN`, nothing is sent** and the backend behaves exactly the same.

| Variable | Meaning |
|---|---|
| `SENTRY_DSN` | Key for the `aeropass-back` project; empty disables observability (local, CI, tests) |
| `SENTRY_ENVIRONMENT` | `prod`, `demo`, `dev` or `simulated`; the dashboard and alerts filter by this |
| `SENTRY_TRACES_SAMPLE_RATE` | Fraction of traced requests in [0, 1]: `0.2` in prod, `1.0` elsewhere. Errors, audit and metrics always go through in full; `/health` is never traced |
| `VERCEL_GIT_COMMIT_SHA` | Set by Vercel; used as the Sentry release |

### How it's wired (constitution 1.1.0, Principle VI)

- Business code **only** uses the hooks in `observability/hooks.py`: `@traced`, `span()`,
  `@audited(describe=...)` and `emit_audit()`. Only `adapters/observability/` imports `sentry_sdk`.
- Event, metric and attribute names live in `observability/telemetry_catalog.py`. A new business
  metric on an audited step is a new `MetricRule` there. Anything not in the catalog never reaches
  Sentry — enforced by `tests/contract/test_telemetry_allowlist.py`.
- Every event, trace, breadcrumb, log and metric passes through `SentryPrivacyFilter`. No request
  body, local variable, query string, auth header or third-party exception message ever leaves the
  process (contract: `specs/002-observabilidad-sentry/contracts/privacy-filter.md`).
- On Vercel, `api/index.py` wraps the app in `FlushTelemetryMiddleware`, which sends the queued
  telemetry after each response via `wait_until`. The passenger never waits on Sentry.
- `GET /health` (database + Redis, no details in the body) is probed every minute by a Sentry
  uptime monitor.
- The dashboard and alerts are configured by hand in Sentry; their definitions and IDs are in
  `specs/002-observabilidad-sentry/contracts/dashboard-and-alerts.md`.

### Preparing the 15-minute demo

The dashboard's business widgets need data, and hourly alerts can't fire during a short
presentation. `seed_demo` runs the passenger flow in-process (fake Clerk, Blob, Redis and QStash;
mock biometric provider) against a **non-production** database and sends real telemetry:

```bash
SENTRY_DSN=<dsn> SENTRY_ENVIRONMENT=demo DATABASE_URL=<non-prod db, migrated> \
  uv run --python 3.11 python -m aeropass.tools.seed_demo --contingencia
```

1. Run it **at least an hour before** the presentation. It prints the self-service and
   auto-rejection rates the dashboard should show. It refuses to run with `SENTRY_ENVIRONMENT=prod`.
2. During the presentation, filter the dashboard by the `demo` environment:
   - **W3**: self-service rate (KR A1.2).
   - **W4**: auto-rejection by reason.
   - **W6**: pass issuance latency.
   - **W7**: `biometric` circuit breaker opening (alert B3, triggered by `--contingencia`).
   - **W8**: inconclusive verifications.
3. To show a live alert, run it again with `--solo-error`. It throws an unhandled error on a route
   that only exists inside the tool; the B1 alert email arrives in under 2 minutes.
4. The self-service alert (B2) only evaluates `prod` over an hour. Show its configuration using the
   seeded data; don't claim it fired live.
