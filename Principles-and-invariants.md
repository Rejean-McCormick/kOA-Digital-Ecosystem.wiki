# Principles & invariants

This page is the “non-negotiables” view of the system. If any of these are violated, treat it as a bug or an incident, not an acceptable tradeoff.

## 1) Truth boundary

- **Canonical truth exists only after compilation** into the canonical truth artifact (the “truth pivot”).
- **Upstream outputs are proposals**, not truth (inputs, extracted claims, resolved claims, validation outputs).
- **Validation is a hard gate**: if validation fails, canonical outputs must not be produced or distributed.

## 2) No redundancy of external contracts

- **Do not copy or restate external artifact contracts** (schemas, canonicalization rules, signing formats, etc.).
- The system points to the pinned external spec and enforces it at boundaries.

## 3) Typed boundaries (no hidden state)

- Components exchange **typed artifacts**, not implicit shared state.
- “Truth” cannot move through side channels; it must go through the declared pipeline and gates.

## 4) Determinism over availability

- Same **pinned inputs + pinned configuration + pinned policies** must yield **identical (or canonically identical)** results.
- Determinism also applies to failure behavior: same pinned context → same class of failure + stable reasons.

## 5) Fail-closed integrity and activation

- If integrity is declared (hashes/signatures/compat rules), **verification is mandatory**.
- If verification cannot be completed or fails, **activation must not proceed**.
- Activation must be **atomic** (no partial activation).

## 6) Immutable canon and governed change

- Canonical artifacts are **immutable once published**.
- Any canon-affecting change is a **new build**, producing new artifacts/IDs (no hot-edits).

## 7) No new facts downstream

- Rendering and execution layers must **not introduce new factual claims**.
- They can only:
  - trace outputs to canonical sources,
  - omit/refuse deterministically under policy,
  - emit governed feedback that becomes new work.

## 8) Offline correctness

- Correctness must not depend on live network calls at the moment of use.
- Runtime behavior is based on verified, activated packs that can be used offline.

## 9) Auditability as a first-class requirement

- Every build/release must leave an auditable trail that can answer:
  - what inputs were used,
  - which policies/configuration applied,
  - which gates ran and why they passed/failed,
  - which outputs were produced and promoted.

## 10) Tenant isolation and pinned trust roots

- Trust roots and acceptance policy are **tenant-scoped** and **pinned**.
- The system must resist downgrade/substitution and cross-tenant trust confusion.

## Quick “invariant check” list

If you’re reviewing a change, confirm:

- Validation failure cannot produce publishable/activatable outputs.
- Any declared integrity mismatch blocks publish/activation (no bypass).
- A component cannot smuggle facts around validation/compile.
- Output is deterministic under pinned context (including error behavior).
- Rendering cannot invent facts and always provides trace coverage or deterministic refusal.
- Activation is atomic and rollback target selection is deterministic.

## 11) System ownership across integrations

- A component may request a durable effect in another system, but it must not mutate that system's database directly.
- Provider-owned state is changed through the provider's owned API/service boundary.
- Cross-system SQL is forbidden for business integration paths.

## 12) Durable external effects are explicit

- External effects are represented by durable operational state (for example, IntegrationOperation + outbox), not hidden best-effort side effects.
- Retry/redrive preserves stable idempotency identity.
- `accepted` is not equivalent to `succeeded` when the provider contract is asynchronous.
- A final receipt closes the operation; until then, the operation is not terminal-success.

## 13) Decision authority does not move through presentation layers

- A decision remains owned by the system/domain that authoritatively creates it.
- For the current civic integration, **Konnaxion/eThikos owns decisions made in Konnaxion/eThikos** and hands them directly to Orgo for execution/orchestration.
- UCKK may publish, display, or diffuse such a decision, but it is not a required relay and does not acquire decision authority merely by presenting it.
- Orgo does not silently reinterpret deliberative context as a decision; it acts on an explicit governed decision handoff.

