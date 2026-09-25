# Domain Model

## Domain glossary

The actual code and API use Spanish domain names (as in the source requirements document); English
glosses are given alongside each term.

| Term (as used in code) | Definition |
|---|---|
| **Pasajero** (Passenger) | The person using AeroPass throughout their airport journey. |
| **DocumentoIdentidad** (Identity Document) | The document used to identify the passenger. |
| **IdentidadDigital** (Digital Identity) | Representation of the passenger's identity, validated for use with AeroPass. |
| **ValidacionBiometrica** (Biometric Validation) | The process that compares the passenger's facial identity against reference information. |
| **Tiquete** (Ticket) | Record that links the passenger to an authorized trip. |
| **Vuelo** (Flight) | The specific air service associated with the passenger's trip. |
| **Aeropuerto** (Airport) | Airport infrastructure where the passenger's journey takes place. |
| **PuertaEmbarque** (Boarding Gate) | The airport point associated with a flight's boarding process. |
| **CredencialAcceso** (Access Credential) | Digital credential that authorizes the passenger's access to defined points (the pass/QR). |
| **PuntoAcceso** (Access Point) | Physical point where AeroPass can validate a credential. |
| **ValidacionAcceso** (Access Validation) | Record of an attempt to use a credential at an access point. |

## Business rules

| ID | Business rule | Applies to |
|---|---|---|
| **RN-01** | A passenger must have at least one valid document to use AeroPass. | Pasajero / DocumentoIdentidad |
| **RN-02** | The passenger's name on the ticket must match the registered document. | Tiquete / DocumentoIdentidad |
| **RN-03** | Biometric validation must succeed to generate an access credential. | IdentidadDigital / ValidacionBiometrica |
| **RN-04** | A credential must have an expiration date and be tied to a specific flight. | CredencialAcceso |
| **RN-05** | A credential cannot be used after it expires. | CredencialAcceso / ValidacionAcceso |
| **RN-06** | A credential cannot be reused at a point with a single-use policy. | CredencialAcceso / ValidacionAcceso |
| **RN-07** | A cancelled flight cannot generate a new access credential. | Vuelo / CredencialAcceso |
| **RN-08** | If automatic validation fails, the case must go to manual review. | ValidacionBiometrica / ValidacionAcceso |
| **RN-09** | AeroPass must not store unnecessary biometric information; it only retains what's required for validation and audit. | IdentidadDigital / ValidacionBiometrica |

> **Traceability to code**: RN-06 (single use) is enforced in `CredentialLifecycleService.consume`
> (see [[Deployment and Operations]] → extension points); RN-04/RN-05 are encapsulated in the
> **State** pattern of `CredencialAcceso` (`EMITIDA` → `ACTIVA` → `CONSUMIDA`/`EXPIRADA`/`REVOCADA`);
> RN-02 and RN-03 are resolved in `domain/verification.py`, consumed by
> `IdentityVerificationFacade`; RN-09 is enforced by observability's `SentryPrivacyFilter` (no
> biometric data or image ever leaves the process toward telemetry) — see [[Observability]].

## Aggregates and roots

| Aggregate | Root | Responsibility |
|---|---|---|
| **Passenger identity** | `Pasajero` | Maintain the identity and valid documents. |
| **Ticket** | `Tiquete` | Associate the passenger with an authorized trip. |
| **Flight** | `Vuelo` | Maintain flight information and its gate. |
| **Access** | `CredencialAcceso` | Control the credential's validity period and use. |

## Class diagram — use case: registration and verification

- **Passenger and Digital Identity**: `Pasajero` manages contact data and initial registration, and
  owns **exactly one** `IdentidadDigital` (1-to-1 relationship). This ensures a single, centralized
  profile per passenger.
- **Document backing**: `IdentidadDigital` is based on **a single** `Documento` (1-to-1
  relationship). This class holds the official data and the `fotoUrl`, and runs the method that
  validates the document is current before continuing the flow.
- **Biometric validation**: once created, `IdentidadDigital` can record **multiple**
  `ValidacionBiometrica` events over time (1-to-0..* relationship). This class runs
  `compararRostros()`, which takes a `fotoCapturada` at the checkpoint, compares it against the
  document photo via an external provider, and stores the `porcentajeCoincidencia` (match
  percentage) and the `resultado` (result).

```mermaid
classDiagram
    class Pasajero {
        +id: UUID
        +datosContacto
        +registrarse()
    }
    class IdentidadDigital {
        +id: UUID
        +estado: EstadoPasajero
        +activar()
    }
    class Documento {
        +tipoDocumento
        +numeroDocumento
        +fotoUrl
        +fechaVencimiento
        +validarVigencia() bool
    }
    class ValidacionBiometrica {
        +fotoCapturada
        +porcentajeCoincidencia
        +resultado
        +compararRostros() ResultadoBiometrico
    }
    Pasajero "1" --> "1" IdentidadDigital : owns
    IdentidadDigital "1" --> "1" Documento : based on
    IdentidadDigital "1" --> "0..*" ValidacionBiometrica : records
```

In the real code, this maps to `domain/verification.py` (comparison rules and thresholds) and to
the `ports/biometric_provider.py` port (`BiometricProvider.evaluate(selfie, referencia) ->
BiometricResult`), which decouple the "how" (MxFace, a generic vision provider, or the in-memory
double) from the "what" (the approve/reject decision, which the domain **always** makes).

## Sequence diagram — registration and verification

- **Data capture**: the process starts when the passenger scans their document and takes a selfie
  from the app. The app fans this out: it sends the document to the Identity service to register
  the initial data, and sends the photo together with the document to the Biometrics service.
- **Biometric matching**: the Biometrics service delegates the technical evaluation to the
  biometric provider (Amazon Rekognition in the reference architecture; MxFace in the real
  implementation), which processes the images and returns a facial match percentage. This
  percentage is stored in `ValidacionBiometrica`, and the final verdict goes back to the Identity
  service.
- **Approval condition**:
  - *Approved* → the Identity service finalizes registration by creating an active
    `IdentidadDigital` and notifies the passenger of success.
  - *Rejected* → the Identity service returns an error to the app, indicating the passenger should
    retry or escalate to a human agent.
- **Reuse (subsequent trips)**: for a passenger who already completed registration, the app checks
  the identity's existence with the Identity service, which validates the previously created
  `IdentidadDigital`, letting the passenger continue without rescanning documents or retaking a
  selfie.

```mermaid
sequenceDiagram
    actor Passenger
    participant App as AeroPass App
    participant IdentitySvc as Identity Service
    participant BiometricSvc as Biometrics Service
    participant Provider as Biometric Provider

    Passenger->>App: Scans document + takes selfie
    App->>IdentitySvc: Sends document data
    App->>BiometricSvc: Sends selfie + document
    BiometricSvc->>Provider: Facial match (liveness + comparison)
    Provider-->>BiometricSvc: Match percentage
    BiometricSvc-->>IdentitySvc: Verdict

    alt Approved
        IdentitySvc->>IdentitySvc: Creates ACTIVE Digital Identity
        IdentitySvc-->>App: Success
        App-->>Passenger: Notifies success
    else Rejected
        IdentitySvc-->>App: Verification error
        App-->>Passenger: Retry or escalate to agent
    end

    opt Subsequent trip
        App->>IdentitySvc: Checks existing identity
        IdentitySvc-->>App: Digital Identity already active
        App-->>Passenger: Continues without rescanning
    end
```

This flow maps 1:1 to the real endpoints — see [[API Reference]]: `POST /v1/identity` →
`POST /v1/biometrics/verifications` → `POST /v1/passes`.

## States

```mermaid
stateDiagram-v2
    [*] --> PENDIENTE_VERIFICACION: POST /v1/identity
    PENDIENTE_VERIFICACION --> VERIFICADO: successful biometric verification
    PENDIENTE_VERIFICACION --> REQUIERE_REVISION_MANUAL: no attempts left / persistent NO_CONCLUYENTE
    VERIFICADO --> [*]

    [*] --> EMITIDA: POST /v1/passes
    EMITIDA --> ACTIVA
    ACTIVA --> CONSUMIDA: valid use at checkpoint (RN-06)
    ACTIVA --> EXPIRADA: expires after 30-60s (RN-05)
    ACTIVA --> REVOCADA
```
