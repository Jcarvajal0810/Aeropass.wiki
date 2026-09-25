# Deployment and Operations

## Deploying to Vercel

1. Connect Neon, a **private** Blob store, Upstash Redis and QStash to the project. Set the
   variables from [`.env.example`](https://github.com/Jcarvajal0810/Aeropass/blob/main/.env.example)
   with `AEROPASS_ADAPTERS=real`.
2. Run migrations against Neon's **direct** URL:
   `DATABASE_URL_DIRECT=… uv run alembic upgrade head`.
3. Deploy (`vercel deploy`). The entry point is
   [`api/index.py`](https://github.com/Jcarvajal0810/Aeropass/blob/main/api/index.py) and the
   region (`gru1`) is set in
   [`vercel.json`](https://github.com/Jcarvajal0810/Aeropass/blob/main/vercel.json). Place Neon,
   Blob and Redis in the same region.
4. Create the dispatcher schedule (idempotent):
   `uv run python -m aeropass.tools.setup_qstash_schedule`, with `QSTASH_TOKEN` and
   `PUBLIC_BASE_URL` configured.
5. Measure issuance latency (SC-002, p95 < 1 s):
   `uv run python -m aeropass.tools.bench_passes --base-url https://<deploy> --tokens tokens.txt`.

## Rotating the QR signing key

1. Generate a new key with a different `kid`:
   `uv run python -m aeropass.tools.gen_signing_key qr-2027`.
2. Update `QR_SIGNING_PRIVATE_KEY` and `QR_SIGNING_KID`.

Every QR lives for at most 60 s, so ones issued with the previous key expire on their own.
Checkpoints fetch the new key from `/.well-known/jwks.json`, which is cached for 5 min.

## Extension points for other teams

This repository explicitly provides the extension points needed by the out-of-scope parts of the
project (see [[Architecture]] → scope):

| Extension | What it's for |
|---|---|
| `CredentialLifecycleService.consume` | Enforces RN-06 (single use); will be used by the checkpoint's validation service |
| `/.well-known/jwks.json` | Lets a future scanner/checkpoint verify the QR's signature without calling the backend |
| Event schemas (`credencial.emitida`, `validacion.fallida`) | Versioned contract for audit and escalation |
| `@traced` / `@audited` hooks | Reusable instrumentation for future services |
| `FlightCatalog` | Integration point for the airline/GDS lookup |

## Real infrastructure vs. reference infrastructure

The real deployment is 100% on Vercel (serverless), not AWS. See [[Architecture]] → section 2 for
the full AWS → Vercel translation table. Operational summary:

| Operational need | How it's solved today |
|---|---|
| Compute / autoscaling | Vercel serverless functions, `gru1` region |
| Relational database | Neon Postgres (Multi-AZ, managed by Neon) |
| Sensitive objects (documents, selfies) | Vercel Blob (private store) |
| Cache / single-use QR | Upstash Redis |
| Asynchronous messaging / retries | Upstash QStash |
| Authentication | Clerk (JWT) |
| Observability | Sentry — see [[Observability]] |

## Out of scope for this repo

Handled by other project teams:

- Checkpoint validation (`validate`).
- Human agent console.
- Airline/GDS integration (`flights`).
- Fault injection (annex C) — see [[Fault Injection]]; the observability signals that verify each
  hypothesis are already in place in this backend.
