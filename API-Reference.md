# API Reference

Integration guide for the frontend. Interactive docs are served at `/docs` on the deploy, and the
schema at `/openapi.json`.

> Field and error-code names below are given exactly as they appear in the real API — the backend's
> JSON payloads use Spanish field names (e.g. `nombre_completo`, `codigo_vuelo`), which this page
> keeps verbatim rather than inventing English equivalents that don't exist in the actual code.

## Endpoint map

| Endpoint | What it does |
|---|---|
| `POST /v1/identity` | Registers document data + photo (multipart) |
| `GET /v1/identity/me` | Passenger status |
| `POST /v1/biometrics/verifications` | Selfie → liveness + facial comparison → digital identity |
| `POST /v1/passes` | Issues or renews the QR (30–60 s, Ed25519-signed) |
| `GET /v1/passes/{id}` | Pass status and history |
| `GET /.well-known/jwks.json` | Public keys to verify the QR |
| `POST /internal/outbox/dispatch` | Scheduled by QStash: retries events and expires QRs |

## General conventions

- **Authentication**: every `/v1/*` endpoint requires `Authorization: Bearer <Clerk session token>`
  (`await getToken()` from the Clerk SDK). In `fake` mode, use `Bearer test:<user_id>`.
- **CORS**: for now all origins are allowed (`GET`, `POST`; `Authorization` and `Content-Type`
  headers; `Retry-After` is exposed). Restrict `allow_origins` in `src/aeropass/main.py` once the
  frontend has a fixed domain.
- **Images**: JPEG, PNG or WebP. Maximum **4 MB per image** and **4.5 MB per request**.
- **Error format** (same for every endpoint):

```json
{ "codigo": "DOCUMENTO_VENCIDO", "mensaje": "...", "detalles": { "campos": ["..."] } }
```

## Endpoints used by the frontend

### 🔐 Session and registration

| Method | Route | Purpose | Body | Success response |
|---|---|---|---|---|
| GET | `/v1/identity/me` | On app start: know whether the user is registered and their status | — | `200` with `PasajeroResponse` |
| POST | `/v1/identity` | Registers the passenger's document | `multipart/form-data`: `nombre_completo`, `tipo_documento` (`CC`/`CE`/`PASAPORTE`), `numero_documento`, `fecha_vencimiento` (`YYYY-MM-DD`), `foto_documento` (file) | `201` (created) or `200` (already existed) with `PasajeroResponse` |

**Routing based on `GET /v1/identity/me`:**

| Response | Screen |
|---|---|
| `404 PASAJERO_NO_REGISTRADO` | Registration |
| `estado = PENDIENTE_VERIFICACION` | Selfie |
| `estado = VERIFICADO` | Pass / QR |
| `estado = REQUIERE_REVISION_MANUAL` | Blocked / support |

### 🤳 Biometric verification

| Method | Route | Purpose | Body | Success response |
|---|---|---|---|---|
| POST | `/v1/biometrics/verifications` | Submits the selfie to compare against the document | `multipart/form-data`: `selfie` (file) | `200` with `ResultadoVerificacionResponse` |

**Handling by `resultado`:**

- `EXITOSO` (successful) → go to the pass screen.
- `FALLIDO` (failed) → show `motivo_fallo` (`LIVENESS`/`COMPARACION`) and `intentos_restantes`
  (remaining attempts).
- `NO_CONCLUYENTE` (inconclusive) → countdown of `reintentar_en_segundos` (30 s), then retry.

### 🎫 Pass / QR

| Method | Route | Purpose | Body | Success response |
|---|---|---|---|---|
| POST | `/v1/passes` | Issues the QR and **renews** it | JSON: `{ "codigo_vuelo": "AV123" }` (max. 16 characters) | `201` with `PaseResponse` |
| GET | `/v1/passes/{credencial_id}` | Pass detail and state history | — | `200` with `DetallePaseResponse` |

Render the QR from the `token` field. Call `POST /v1/passes` again every
`renovar_en_segundos`, because the token expires after ~45 s (configurable between 30 and 60 s).

## Response types (TypeScript, reference for mapping to Dart models)

```typescript
type EstadoPasajero = "PENDIENTE_VERIFICACION" | "VERIFICADO" | "REQUIERE_REVISION_MANUAL";
type EstadoCredencial = "EMITIDA" | "ACTIVA" | "CONSUMIDA" | "EXPIRADA" | "REVOCADA";

interface PasajeroResponse {
  id: string;
  nombre_completo: string;
  tipo_documento: "CC" | "CE" | "PASAPORTE";
  numero_documento_enmascarado: string;
  fecha_vencimiento: string;
  estado: EstadoPasajero;
  intentos_fallidos: number;
  identidad_id: string | null;
}

interface ResultadoVerificacionResponse {
  intento_id: string;
  resultado: "EXITOSO" | "FALLIDO" | "NO_CONCLUYENTE";
  motivo_fallo: "LIVENESS" | "COMPARACION" | null;
  score_liveness: number | null;
  score_comparacion: number | null;
  estado_pasajero: EstadoPasajero;
  intentos_restantes: number;
  identidad_id: string | null;
  reintentar_en_segundos: number | null;
}

interface PaseResponse {
  credencial_id: string;
  token: string;               // QR content
  codigo_vuelo: string;
  permisos: string[];
  estado: EstadoCredencial;
  emitida_at: string;
  expira_at: string;
  renovar_en_segundos: number;
}

interface DetallePaseResponse {
  credencial_id: string;
  codigo_vuelo: string;
  estado: EstadoCredencial;
  emitida_at: string;
  expira_at: string;
  historial: {
    estado_anterior: EstadoCredencial | null;
    estado_solicitado: EstadoCredencial;
    aceptada: boolean;
    motivo: string | null;
    created_at: string;
  }[];
}

interface ErrorResponse {
  codigo: string;
  mensaje: string;
  detalles?: { campos?: string[] };
}
```

## Errors the frontend must handle

| Code | HTTP | Where | What to show |
|---|---|---|---|
| `NO_AUTENTICADO` | 401 | All | Return to Clerk login |
| `DATOS_INVALIDOS` | 422 | Registration, selfie, pass | Highlight the fields in `detalles.campos` |
| `DOCUMENTO_VENCIDO` | 422 / 403 | Registration / pass | "Your document has expired" |
| `DOCUMENTO_YA_REGISTRADO` | 409 | Registration | "That document is already in use" |
| `CUENTA_YA_REGISTRADA` | 409 | Registration | Go to `/me` |
| `PASAJERO_NO_REGISTRADO` | 404 | `/me`, selfie | Go to Registration |
| `ESTADO_NO_PERMITE_VERIFICACION` | 409 | Selfie | Refresh `/me` and redirect |
| `IMAGEN_DEMASIADO_GRANDE` | 413 | Registration, selfie | "Max. 4 MB", compress the image |
| `FORMATO_NO_ADMITIDO` | 415 | Registration, selfie | "Use JPG, PNG or WebP" |
| `ALMACENAMIENTO_NO_DISPONIBLE` | 503 | Registration | "Please try again" |
| `IDENTIDAD_NO_ACTIVA` | 403 | Pass | Go to verification |
| `LIMITE_EMISION_EXCEDIDO` | 429 | Pass | Wait for the `Retry-After` header |
| `CREDENCIAL_NO_ENCONTRADA` | 404 | Pass detail | "Pass not found" |

## Full flow

```
Login with Clerk
   └─ GET /v1/identity/me
        ├─ 404 ──────────────► POST /v1/identity ──┐
        ├─ PENDING ◄─────────────────────────────┘
        │     └─ POST /v1/biometrics/verifications (retries on failure)
        └─ VERIFIED
              └─ POST /v1/passes  ⟳ every renovar_en_segundos
                    └─ GET /v1/passes/{credencial_id} (detail)
```

## Endpoints not used by the frontend

| Method | Route | Who uses it |
|---|---|---|
| GET | `/.well-known/jwks.json` | Public (no auth). Only for a future scanner/checkpoint app that verifies the QR's signature. |
| POST | `/internal/outbox/dispatch` | QStash only (requires a signature). Doesn't appear in Swagger. |
