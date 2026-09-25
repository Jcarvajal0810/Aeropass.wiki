# Architecture Decision Records (ADR)

## ADR-001: Translate the AWS/Next.js reference architecture to a serverless stack on Vercel

- **Status**: Accepted
- **Date**: constitution v1.1.0
- **Context**: the project's reference architecture document specifies AWS (CloudFront/WAF, API
  Gateway + Cognito, ECS/Fargate, RDS, ElastiCache, S3, EventBridge/SQS, Rekognition,
  CloudWatch/X-Ray). The backend team deploys and operates on Vercel.
- **Decision**: fix a canonical stack — Python 3.11+/FastAPI, Neon Postgres, Vercel Blob, Upstash
  Redis, Upstash QStash, Clerk, Vercel serverless — and explicitly translate each piece of the
  reference before using it (see [[Architecture]] → translation table). No AWS document is used
  "as-is."
- **Alternatives considered**: deploying directly on AWS following the reference literally; using
  Next.js as the API framework instead of FastAPI.
- **Consequences**: development speed and end-to-end managed operation are gained (less own
  infrastructure to maintain); fine-grained network/VPC control like the AWS reference is given up,
  and every endpoint must apply its own validations since there's no centralized API Gateway.

## ADR-002: Observability behind hooks, implemented with Sentry instead of OpenTelemetry + Grafana Cloud

- **Status**: Accepted
- **Date**: spec 002-observabilidad-sentry
- **Context**: the project's observability design recommends OpenTelemetry as the instrumentation
  layer and Grafana Cloud as the metrics/traces/logs backend (see [[Observability]]).
- **Decision**: implement the "Observability" row directly with the Sentry SDK, provided every
  span, audit record and metric passes through the hooks in `observability/hooks.py` (`@traced`,
  `@audited`, `span()`, `emit_audit()`). Only `adapters/observability/` may import `sentry_sdk`.
- **Alternatives considered**: adopting OpenTelemetry + Grafana Cloud from day one, as the
  reference design recommends.
- **Consequences**: moving to OpenTelemetry later only requires replacing the sink behind the
  hooks, without touching domain or services. In the meantime, the backend and the checkpoint
  (once it exists) don't literally share the same OTel instrumentation model described in the
  reference design.

## ADR-003: Circuit breaker + Factory for biometric providers

- **Status**: Accepted
- **Context**: the facial-comparison provider is an unstable external dependency (variable latency,
  limited quota on MxFace's free tier) and must be swappable without touching the domain
  (constitution Principle III/V).
- **Decision**: every biometric provider implements the same `Protocol`
  (`ports/biometric_provider.py`); `BiometricProviderFactory` instantiates the configured adapter
  (`mock` / `mxface` / `vision`) and wraps it in a circuit breaker (`ResilientBiometricProvider`)
  with an explicit timeout. A provider failure never blocks the request: it translates into a
  `NO_CONCLUYENTE` (inconclusive) verdict.
- **Alternatives considered**: coupling the Identity service directly to a single biometric
  provider's SDK.
- **Consequences**: switching providers (or adding a new one) is adding an adapter, not modifying
  existing code (open/closed); the extra complexity of maintaining the generic `Protocol` and
  circuit breaker is accepted.

## ADR-004: Single-use, signed, short-lived QR (30–60 s), via the Builder pattern

- **Status**: Accepted
- **Context**: RN-04, RN-05 and RN-06 require the credential to have an expiration, be tied to a
  specific flight, and not be reusable once consumed at a single-use point.
- **Decision**: build the `CredencialAcceso` with a Builder that validates every rule before
  issuing (an incomplete or invalid credential **cannot be built**), sign it with Ed25519, and
  expose the public keys via `/.well-known/jwks.json` (cached 5 min) so a future checkpoint can
  verify the signature without depending on this backend on the critical path.
- **Alternatives considered**: long-lived tokens with centralized revocation checked at every
  checkpoint (higher coupling and latency on the checkpoint's critical path).
- **Consequences**: the checkpoint can verify offline (with only the public key), which helps the
  ≤60 s per-passenger latency target (see [[Volumetry and Capacity]]); in exchange, the app must
  actively renew the pass every `renovar_en_segundos` while the passenger waits.
