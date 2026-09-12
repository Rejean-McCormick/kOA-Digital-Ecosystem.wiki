# Integration — Orgo ↔ Konnaxion

This page defines the **kOA-owned operational contract** between Konnaxion/eThikos and Orgo while preserving each system's ownership boundary.

The integration is bidirectional but the two directions have different authorities:

```text
Konnaxion / eThikos decision
        ↓ direct governed handoff
Orgo Signal / workflow / Case / Tasks
        ↓ governed external effect
Orgo IntegrationOperation + Outbox
        ↓
Konnaxion-owned impact / observation record
```

**UCKK is optional.** It may publish, display, or diffuse a decision, but it is not a mandatory relay between Konnaxion and Orgo and does not become the authority over a Konnaxion/eThikos decision.

The ownership rules are:

- **Konnaxion/eThikos owns the deliberative decision** that originates there.
- **Orgo owns orchestration and operational workflow state** after a decision is handed off.
- **Konnaxion owns mutation of Konnaxion state** when Orgo publishes an impact or observation back.
- **UCKK may be a distribution/publication surface**, not a required decision gateway.
- **No cross-system SQL is allowed.**

---

## Direction A — Konnaxion/eThikos → Orgo

### Purpose

A decision produced in Konnaxion/eThikos must be able to become governed work in Orgo **directly**.

Target flow:

```text
Konnaxion/eThikos
  deliberation / decision
        ↓
authenticated direct adapter
        ↓
Orgo Signal ingestion boundary
        ↓
pinned WorkflowVersion
        ↓
Case + Tasks + governed lifecycle
```

### Authority

The adapter transports a decision; it does not create authority. The authoritative source remains the Konnaxion/eThikos decision record.

Orgo must preserve a stable source identity, correlation context, and duplicate-suppression identity. A replay of the same decision must not create a second business consequence.

The corrected A014 path must therefore stop treating `UCKK-D009` or an Assembly publication as the canonical authority trigger. Existing A014 identifiers can remain as historical/demo references where useful, but a **new Konnaxion-owned decision identity must be defined by the implementation rather than invented in documentation**.

### Current validation status

As of 2026-09-12, this direct Konnaxion/eThikos → Orgo path is the **target contract but has not yet been runtime-validated**. The previous T0 path proved Orgo Signal/Case/Task mechanics under a UCKK-centered trigger, which is now considered architecturally superseded.

---

## Direction B — Orgo → Konnaxion

### Purpose

Some Orgo workflows produce durable outcomes that must become Konnaxion-owned records. The reference pattern is a governed external effect:

```text
Orgo business mutation
+ IntegrationOperation
+ OutboxMessage
        ↓ same transaction
commit
        ↓
Orgo worker
        ↓
Konnaxion adapter / HTTP bridge
        ↓
Konnaxion-owned service mutation
        ↓
receipt
```

This keeps the business transaction, delivery attempt, retries, and provider result separately observable.

### Orgo-side contract

#### IntegrationOperation

An `IntegrationOperation` is the durable Orgo record for an external effect. It is separate from Case/Task state.

Typical fields include:

```text
organization_id
provider
operation
subject_type / subject_id
external_reference
status
idempotency_key
correlation_id
request_metadata
receipt / error
started_at / completed_at
```

Supported Konnaxion operations are allowlisted. For the A014 reference path, `publish` is the required operation.

#### OutboxMessage

The `OutboxMessage` is created in the same transaction as the business state that authorizes the external effect. The worker claims the message and invokes the provider adapter.

This gives the integration retry safety without re-running the originating business workflow.

---

## Bridge configuration

The Orgo Konnaxion adapter is configured with:

```text
KONNAXION_BRIDGE_URL
KONNAXION_BRIDGE_TOKEN
```

The token is runtime configuration. It must not be persisted into scenario packs, documentation, logs, or audit payloads.

In local Windows development, the provider may run as a Python service on the host while the Orgo worker runs natively. If the worker runs in Docker, the provider URL must use a host-reachable address rather than `127.0.0.1` inside the container.

---

## Provider envelope

A publish request carries stable operation identity and correlation context, conceptually:

```json
{
  "operation_id": "uuid",
  "organization_id": "uuid",
  "operation": "publish",
  "idempotency_key": "stable-key",
  "correlation_id": "correlation-id",
  "subject": {
    "type": "case",
    "id": "uuid"
  },
  "input": {}
}
```

The provider must treat `idempotency_key` as a durable duplicate-suppression boundary.

---

## Receipt semantics: `accepted` is not `succeeded`

A provider may return either a final success or an asynchronous acceptance.

```json
{
  "status": "succeeded",
  "external_reference": "provider-owned-reference",
  "data": {}
}
```

or:

```json
{
  "status": "accepted",
  "external_reference": "provider-owned-reference",
  "data": {}
}
```

`accepted` means the provider durably accepted responsibility for the request. It does **not** mean the external effect is complete.

If the provider returns `accepted`, Orgo keeps the IntegrationOperation non-terminal until a final authenticated, idempotent receipt closes it as `succeeded` or `failed`.

A demo or operator workflow must not treat `accepted` as success by implication.

---

## Failure and redrive

Provider failures do not roll back already-committed Orgo work. Instead:

```text
provider unavailable / unconfigured / transient failure
        ↓
Outbox retry
        ↓
retry budget exhausted
        ↓
OutboxMessage = DEAD
IntegrationOperation = FAILED
```

When the provider is healthy again, recovery is performed by the **canonical Orgo redrive path** for the existing outbox message. Do not re-run the originating scenario merely to recreate the external request.

A correct redrive preserves the original business idempotency key so Konnaxion produces at most one durable business effect.

---

## Konnaxion-side ownership

The HTTP bridge is only a transport boundary. The actual mutation must be performed by a Konnaxion-owned service in the selected World/Release context.

For world-scoped demo operation, the provider resolves the selected World and current Release before persisting the Konnaxion-owned record.

The provider must never ask Orgo to write directly into Konnaxion tables, and Orgo must never connect to the Konnaxion database for business mutation.

---

## A014 J30 validated reference

The validated outbound path currently uses:

```text
demo_id           = uckk-pedagogy-pilot-a014
workflow           = uckk_pedagogy_pilot
correlation        = corr.uckk.A014.D009
J30 impact ref     = impact:UCKK-A014:day30:v1
J30 idempotency    = uckk:A014:impact:J30:v1
World              = uckk-a014
Release            = r1
```

These identifiers document the existing demo evidence. They do **not** make UCKK the authority for the corrected inbound decision flow.

On 2026-09-12, the existing failed J30 delivery was redriven through the canonical Orgo API path. The existing IntegrationOperation moved `FAILED → RUNNING → SUCCEEDED`, the Konnaxion provider returned HTTP 200 with a final `succeeded` receipt, and Konnaxion contained **exactly one** Day-30 Impact for `impact:UCKK-A014:day30:v1`.

The Day-30 impact is a synthetic demo fixture and remains labeled `synthetic_demo_fixture`.

---

## Operator acceptance criteria

### Konnaxion/eThikos → Orgo

A direct inbound handoff is complete only when all of the following are true:

- a Konnaxion/eThikos-owned decision is the source authority;
- the decision reaches Orgo without requiring UCKK as an intermediary;
- exactly one Orgo business consequence is created for a stable decision identity;
- replay is idempotent and conflicting payloads fail explicitly rather than mutating silently;
- correlation links Konnaxion/eThikos and Orgo evidence.

### Orgo → Konnaxion

A successful publication is complete only when all of the following are true:

- the Orgo IntegrationOperation is `SUCCEEDED`;
- any asynchronous receipt is final, not merely `accepted`;
- Konnaxion contains exactly one provider-owned record for the stable idempotency/external reference;
- the correlation ID links Orgo and Konnaxion evidence;
- no cross-system SQL was used;
- replay/redrive does not create a duplicate business effect.

The outbound J30 criteria above are now **PASS**.

For the current validation state and next work, see [Status — 2026-09-12](Status-2026-09-12) and [UCKK A014 validation snapshot — 2026-09-12](Validation-UCKK-A014-2026-09-12).
