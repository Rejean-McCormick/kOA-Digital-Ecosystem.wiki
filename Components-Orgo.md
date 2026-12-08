# Orgo — work and durable integration owner

Orgo owns operational Signals, WorkflowVersions, Cases, Tasks, IntegrationOperations and outbox/reconciliation state. It **does not** become a global ecosystem control plane, civic decision authority, Kristal validator or host privileged operator.

## Operational ownership and interfaces

> Source: `docs/1-Overview/Components-Orgo.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Responsibilities

- accept governed work inputs through explicit integration contracts;
- authorize and execute Orgo-owned workflows;
- persist Cases, Tasks and IntegrationOperations;
- make external effects reliable through outbox/idempotency/reconciliation;
- expose operational status without taking ownership of source-system domain state.

### Ownership boundary

Orgo may request external actions, but the receiving system owns its own state transition. No integration grants Orgo direct writes into another system's database or authoritative state.

## Qualified Konnaxion boundary (local, 2026-09-21)

- `governance.decision.execute/1.0.0`: finalized Konnaxion DecisionRecord → Orgo Signal/Workflow/Case/Task.
- `accountability.impact.publish/1.0.0`: Orgo durable impact/outbox → Konnaxion receiver with idempotent replay and divergent replay conflict.

The dated repository E2E evidence qualifies **these scoped local paths**. It does not assert all integrations are implemented, a real Tandem VPS exists or production operation has been proven.

## Reliability and authority

- `accepted` is not `succeeded`; acknowledge and reconcile durable side effects separately.
- An idempotency key reused with different content is a protocol conflict.
- Orgo manages only Orgo-owned database state; a receiver authorizes its own changes.
- Kristal actionability does **not** give Orgo an automatic mandate to execute; an approved owner contract and admission gate are required.
- Working/reference recognition and release/activation decisions remain Kristal/host owner gates, not Orgo runtime gates.

See [IK handoff evidence](Integration-Orgo-Konnaxion), [Tandem profile](Integration-Tandem-VPS), and repository `docs/status/current.md`.
