# Testing Strategy

## Objective

Verify that the system's main functions behave correctly in isolation, especially those related to
identity validation, ticket validation, QR generation and access control. It's not just about
checking the happy path, but also what happens with invalid data, expired documents, cancelled
flights, external service errors, or attempts to reuse a credential that's no longer valid.

## What is tested

| Service | Functionality to test |
|---|---|
| **Identity Service** | Document validation, name matching and biometric result |
| **Flight Service** | Flight lookup and validation for QR generation |
| **QR Service** | QR generation, expiration and validation |

At this level, we don't aim to test external elements such as the phone's camera, the real
biometric provider, or the cloud infrastructure: these are replaced with mocks or test doubles to
control their responses (see [[Local Development Guide]] → biometric provider).

## Test case matrix

| ID | Scenario | Input | Expected result |
|---|---|---|---|
| TU-01 | Valid passenger | Document and ticket match | Validation approved |
| TU-02 | Different name | Different names | Validation rejected |
| TU-03 | Expired document | Expiration date in the past | Rejection |
| TU-04 | Valid biometrics | Match above the threshold | Validation approved |
| TU-05 | Invalid biometrics | Match below the threshold | Review/rejection |
| TU-06 | Valid flight | Active flight | Can continue |
| TU-07 | Cancelled flight | Status = cancelled | Do not generate QR |
| TU-08 | Valid QR | QR tied to the flight | Access authorized |
| TU-09 | Expired QR | Expiration date passed | Access rejected |
| TU-10 | Used QR | Credential already consumed | Access rejected |

This covers normal, negative and boundary cases.

## Business rule tests

Example with **RN-02** (the passenger's name on the ticket must match the document):

| Ticket | Document | Expected result |
|---|---|---|
| José David Toro | José David Toro | VALIDATION APPROVED |
| José David Toro | Juan David Toro | VALIDATION REJECTED |

This demonstrates that the domain model's rules (see [[Domain Model]]) actually end up reflected in
the software.

## Edge cases

- Compound/multi-part names.
- Ticket belonging to another passenger.
- QR used exactly at the expiration boundary.
- Flight cancelled after the QR was generated.
- Flight gate changed.
- Biometric service not responding.
- Tampered QR.
- User trying to enter twice with the same QR.

The happy path isn't enough: boundary values, invalid inputs and critical business rules are also
tested.

## Unit test example (Python + Pytest)

```python
def test_reject_ticket_when_name_does_not_match():
    ticket = Ticket(
        passenger_name="Jose David Toro"
    )
    document = IdentityDocument(
        holder_name="Juan David Toro"
    )
    result = validation_service.validate_name(
        ticket,
        document
    )
    assert result.is_valid is False
```

```python
def test_reject_expired_qr():
    credential = AccessCredential(
        status="ACTIVE",
        expires_at="2026-09-10T18:00:00"
    )
    result = credential.is_valid(
        current_time="2026-09-10T18:01:00"
    )
    assert result is False
```

## Test doubles

```
Identity Service
      ↓
Biometric Provider
```

In the test, the **real Biometric Provider** is replaced with **MockBiometricProvider**,
controlling the result:

- 95% → approved
- 5% → rejected
- timeout → error

This allows different scenarios to be tested repeatably. In this repository this already exists as
real code: `MockBiometricAdapter` (see [[Local Development Guide]]), driven by the
`MOCK:<marker>` marker in the image.

## Automation

```
Developer
   ↓
Git Push
   ↓
GitHub Actions
   ↓
Install dependencies
   ↓
Run Pytest
   ↓
Generate coverage
   ↓
Tests OK?
   ├── Yes → continue pipeline
   └── No → block deployment
```

**Coverage target**: at least 80% of domain and application logic. 80% coverage alone doesn't mean
the software is sound; explicit tests must also exist for the critical rules (RN-01 through RN-09).

## Real test structure in the repository

```
tests/
├── unit/          domain and adapter logic in isolation (e.g. test_mock_biometric_adapter.py)
├── contract/       adapter compatibility with the real provider's shape (e.g. test_mxface_adapter_contract.py, test_telemetry_allowlist.py)
└── integration/    against a real database (TEST_DATABASE_URL or an embedded Postgres via pgserver)
```

```bash
uv run pytest                                     # unit, contract and integration
uv run ruff check . && uv run ruff format --check . && uv run mypy
```

Tests never touch the network or a real Sentry DSN (they capture telemetry with an in-memory
transport, `tests/support/sentry_capture.py`), and never spend real biometric provider quota (see
[[Local Development Guide]]).
