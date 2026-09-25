# Fault Injection Module

> **Status in this repository**: fault injection (architecture annex C) is **out of scope** for this
> backend — see [[Architecture]] → scope. The observability signals needed to verify each hypothesis
> described below **are** implemented here (spec 002, see [[Observability]]). This page documents
> the full module design so the team that implements it (or a future cycle of this same repo) has
> the complete contract.

This module deliberately and controllably triggers the failure conditions the system will encounter
in operation, and verifies it behaves as the business case promises. This isn't an engineering
hygiene practice: it's **the instrument that produces the evidence** for three Key Results that,
without it, would remain unsupported claims.

## Purpose and link to the OKRs

| KR | What it commits to | What the module contributes |
|---|---|---|
| **A2.5** | Contingency proven at every checkpoint, degradation in ≤60 s | The only mechanism that generates the proof; without deliberate injection, the KR would only be verified during a real incident |
| **A2.2** | Zero false accepts at checkpoints | The adversarial family (below) provides the evidence; no metric alone can detect a false accept |
| **A2.3** | False rejections ≤1% and escalation resolved in ≤90 s | Measures escalation behavior under load and degradation, not just under normal conditions |
| **A2.4** | Checkpoint p95 latency ≤3 s and p99 ≤5 s | Verifies targets hold with degraded dependencies |
| **A2.1** | Availability ≥99.9% during operating hours | Validates that redundancy mechanisms respond as designed, before relying on them |

**The verb is precise**: a *proven* contingency is one that was triggered, observed and measured. A
documented contingency that's never been exercised does not satisfy KR A2.5.

## Fundamental constraint

> **No experimenting on a real passenger.** The common chaos-engineering practice of triggering
> failures in production to discover weaknesses is unacceptable here. A failed experiment on a
> security filter translates into a person missing a flight, which directly contradicts the
> commitment of zero flights delayed because of AeroPass.

That's why the module is organized into execution levels with an increasing, strictly bounded
blast radius.

| Level | Scope | What it lets you test | Blast radius |
|---|---|---|---|
| **N0 · Tests** | Automated CI suite | Timeouts, retries, circuit breakers, handling of degraded responses | None; runs on every code change |
| **N1 · Lab** | Physical bench with a real reader + a link replica | Downed/degraded link, clock drift, expired keys, degraded camera | None; the level where checkpoint contingency is actually tested |
| **N2 · Pre-production** | Production-equivalent environment, synthetic load | Infrastructure failures, external dependencies, zone loss, demand spikes | None for the passenger |
| **N3 · Production** | Bounded window, off-hours, isolated checkpoint | Final per-checkpoint contingency certification, with an operator present | Controlled and reversible; requires prior authorization and automatic abort conditions |

Effort is concentrated on **N1 and N2**. N3 doesn't exist to discover weaknesses — that's already
happened before — but to **certify to the client** that a specific checkpoint degrades correctly,
which is what KR A2.5 requires.

## Resilience fault family

The catalog is derived from the system's concrete architecture and external dependencies, not from
a generic list. Randomly killing a container adds little; simulating the airport link going down
provides the project's central piece of evidence.

| ID | Condition | How it's injected | Hypothesis to verify | KR |
|---|---|---|---|---|
| F1 | Airport link interrupted | Outbound block at the lab bench | The reader validates locally; the buffer loses no events; degradation completes in ≤60 s | A2.5 |
| F2 | Degraded link (latency/loss) | Network emulation | p95 stays on target or switches to contingency before breaching it | A2.4 |
| F3 | Facial comparison unavailable | Failure proxy over the dependency | Cases escalate to an agent without stopping the line | A2.3 |
| F4 | Facial comparison with high latency | Injected delay | Timeout applies; the connection pool isn't exhausted | A2.4 |
| F5 | Airline API unavailable | Failure proxy | Flight status resolved from cache with an age marker | A3.5 |
| F6 | Airline API with stale data | Manipulated response with an old timestamp | The system detects staleness and doesn't present outdated data | A3.5 |
| F7 | Database failover | Forced failover between zones | Automatic reconnection; no in-flight validation is lost | A2.1 |
| F8 | Reuse-control cache unavailable | Node termination | Anti-reuse degrades to local control without opening a reuse window | A2.2 |
| F9 | Clock drift on the reader | Deliberate offset (lab mode) | Detected and alarmed before causing mass rejection | A2.3 |
| F10 | Expired verification keys | Key rotation blocked | Preventive alarm and grace window; no widespread rejection | A2.3 |
| F11 | Signing service unavailable | Temporary permission withdrawal | No new credentials are issued; valid ones keep working | A2.1 |
| F12 | Expired reader certificate | Clock advance / test certificate | The device is explicitly marked out of service | A2.1 |
| F13 | Loss of an availability zone | Zonal outage scenario | Capacity redistributed without validation loss | A2.1 |
| F14 | Escalation queue saturation | Massive case injection | Resolution time on target, or reinforcement kicks in | A2.3 |
| F15 | Demand spike from simultaneous boardings | Synthetic load generator | Latency on target; autoscaling responds before degrading | A2.4 |
| F16 | Agent console unavailable | Service cut | Documented and exercised manual procedure; the filter doesn't stop | A2.5 |
| F17 | Degraded camera / poor lighting | Physical bench, controlled conditions | False rejection on target; distinguished from a system failure | A2.3 |
| F18 | Liveness-detection quota exhaustion at peak hour | Simulated rate limiting | Cases queued/escalated, without rejecting legitimate passengers | A2.3 |

## Adversarial family: security and accuracy

Doesn't simulate failures, but **deliberate attempts to bypass the control**. Necessary because a
false accept **isn't observable**: from the system's point of view it looks like a correct
operation. The zero-false-accepts commitment only holds up with periodic, recorded adversarial
testing.

| ID | Attempt | Expected result | KR |
|---|---|---|---|
| A1 | Expired credential presented | Rejected for expiration, with a message distinct from a biometric rejection | A2.2 |
| A2 | Same token reused at two checkpoints | Second use rejected, even in contingency mode | A2.2 |
| A3 | Invalid signature / foreign material | Rejected at the reader, without a cloud lookup, with the attempt logged | A2.2 |
| A4 | Valid credential for a different flight/date | Rejected for flight mismatch | A2.2 |
| A5 | Legitimate credential presented by another person | Rejected at the checkpoint's facial verification | A2.2 |
| A6 | Presentation attack (printed photo, screen, mask) | Liveness detection and rejection, with the attempt type logged | A2.2 |
| A7 | Tampered document at registration | Rejected against the authoritative source | A2.2 |
| A8 | High facial similarity between different people | Escalated to human review, not automatically accepted | A2.2 / A2.3 |
| A9 | Screenshot of the credential shared with a third party | Rejected due to expiration of the rotating credential | A2.2 |
| A10 | Manipulation of the passenger's device clock | Rejected: validity is evaluated against the verifier's clock, not the issuer's | A2.2 |

## Method: the experiment as a hypothesis

An experiment isn't "trigger a failure and see what happens." It consists of declaring in advance
what's expected to happen, and checking whether the system confirms or disproves it.

**Example — F1: airport link interrupted**

| Field | Value |
|---|---|
| Steady state | Successful validations ≥99% and p95 latency ≤3 s, measured at the reader over the preceding 15 min |
| Hypothesis | When the link is interrupted, the reader keeps validating locally; the success rate doesn't drop below 99%; degradation completes in ≤60 s; the buffer loses no events and sends them once restored |
| Level | N1 lab → N2 pre-production → N3 certification |
| Blast radius | One reader on the test bench |
| Duration | 10 minutes |
| Abort conditions | Success rate <95% · manual intervention · stop button |
| Success criterion | Hypothesis confirmed across three consecutive runs |
| Evidence | Experiment dashboard + event log for the period |

**No experiment runs without the metric that judges it.** The observability platform
([[Observability]]) is a prerequisite for the injection module; reversing that order produces
experiments whose result no one can interpret.

## Injection tools

Selection criterion: all MVP tooling must run on any team member's machine, with no cloud cost or
dedicated environment. Cloud tools are added only once pre-production exists.

### Tools ruled out

| Tool | What it is | Why it doesn't apply |
|---|---|---|
| Chaos Monkey | Random instance termination | Operates on VM autoscaling groups; the project uses serverless containers; the tool is archived |
| Chaos Mesh / LitmusChaos | Mature, open-source chaos platforms | Kubernetes-native; the project doesn't use Kubernetes |
| Commercial chaos platforms | Managed service with a catalog and GUI | Unjustified recurring cost while the catalog is covered by free tools |

### MVP tooling

| Tool | What it injects | Scenarios it covers | Cost |
|---|---|---|---|
| **Toxiproxy** | Latency, timeouts, cuts and bandwidth limits over any intermediated TCP connection | F3, F4, F5, F7, F8, F18 | Free |
| **WireMock** | Simulated external dependency with programmable failures | F5, F6 | Free |
| **Pumba** | Container termination, pausing and network degradation | F7, F8, F16 | Free |
| **OS-level network emulation** | Latency, jitter and packet loss on the verifier's interface | F1, F2 | Included |
| **Simulated clock library** | Time offset within a process, without altering the host clock | F9, A10 | Free |
| **Load generator** | Sustained concurrency and demand spikes | F14, F15 | Free |
| **Declarative experiment framework** | Experiments as versioned files, with steady state and abort conditions | All | Free |
