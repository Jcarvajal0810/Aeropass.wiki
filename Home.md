# AeroPass — Backend

Welcome to the technical wiki for the **AeroPass** backend, the platform that lets a passenger
register their ID document, get verified biometrically (liveness + facial comparison), and receive
a **single-use dynamic QR pass** to skip the lines at airport checkpoints.

This repository implements the backend (Python 3.11+ · FastAPI) consumed by the passenger's mobile
app ([`AeroPass-App`](https://github.com/mate2000/AeroPass-App), Flutter).

> **Business value promises** (the source of every architecture decision in this project):
> 1. Reduce checkpoint transit time to **60 seconds or less**.
> 2. Protect biometric data in **strict compliance with Law 1581** (Colombia).

## Quick links

| Resource | Link |
|---|---|
| Repository | [Jcarvajal0810/Aeropass](https://github.com/Jcarvajal0810/Aeropass) |
| Deploy (Vercel) | [aeropass-lac.vercel.app](https://aeropass-lac.vercel.app) |
| Interactive docs (Swagger) | `/docs` on the deploy |
| OpenAPI schema | `/openapi.json` |
| Frontend (Flutter) | [mate2000/AeroPass-App](https://github.com/mate2000/AeroPass-App) |
| UI prototype (Figma) | [AeroPass Mobile App Design](https://www.figma.com/make/C9YKg6t6Xf27tEQMFFuAlU/AeroPass-Mobile-App-Design?fullscreen=1&t=HrkW3tckKKaBBB2F-1&code-node-id=0-6) |
| Project constitution | [`.specify/memory/constitution.md`](https://github.com/Jcarvajal0810/Aeropass/blob/main/.specify/memory/constitution.md) |

## Wiki map

| Page | Content |
|---|---|
| [[Architecture]] | Reference architecture (conceptual) + real implementation architecture (Vercel serverless), mandatory design patterns |
| [[Domain Model]] | Glossary, business rules (RN-01 to RN-09), aggregates, class and sequence diagrams |
| [[API Reference]] | Endpoints, conventions, error codes, response types, full flow |
| [[Local Development Guide]] | Local setup, adapter modes (`fake`/`real`), biometric provider testing |
| [[Testing Strategy]] | Unit test plan, case matrix, test doubles, CI automation |
| [[Volumetry and Capacity]] | Load assumptions, TPS, load test scenarios, acceptance criteria |
| [[Observability]] | Observability platform (design) + real implementation with Sentry |
| [[Fault Injection]] | Fault injection module: levels, fault catalog, adversarial tests |
| [[Deployment and Operations]] | Deploying to Vercel, key rotation, extension points for other teams |
| [[ADRs]] | Architecture decision record |

## What this repository does (scope)

| In scope | Out of scope (other teams) |
|---|---|
| ID document registration | Checkpoint validation (`validate`) |
| Biometric verification (liveness + facial comparison) | Human agent console |
| Digital identity creation | Airline/GDS integration (`flights`) |
| Dynamic QR pass issuance and renewal | Fault injection (annex C) — the observability signals that support it are already in place |
| Observability of the backend itself | Airport operator admin panel |

## Tech stack (summary)

Python 3.11+ · FastAPI · Neon Postgres · Vercel Blob · Upstash Redis · Upstash QStash · Clerk ·
Vercel (`gru1` region) · Sentry.

See [[Architecture]] for the full rationale and the translation table from the reference
architecture (AWS) to this real stack.
