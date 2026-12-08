# Integration — Konnaxion ↔ Orgo (locally qualified IK boundary)

**Evidence status:** integration qualification documented **2026-09-21** for the scoped local runtime, *not* a general production certificate or evidence for every possible adapter. The older wiki wording about a direct path remaining unqualified is superseded by the repository's dated test record.

## Konnaxion → Orgo

A finalized Konnaxion-owned `DecisionRecord` is handed to Orgo under `governance.decision.execute/1.0.0`, with explicit mandate/authority context. The qualified local scenario exercised **DecisionRecord → Orgo Signal → Workflow → Case → Task**. Orgo owns the work it creates; the original civic decision remains Konnaxion-owned.

## Orgo → Konnaxion

Operational impact uses `accountability.impact.publish/1.0.0`. Orgo owns its `IntegrationOperation`/outbox/retry/reconciliation; Konnaxion owns its receiving impact state. The qualified local tests covered idempotent replay and divergent replay conflict.

## What qualification does not mean

- No cross-system database writes or ownership transfer.
- No automatic claim that all Konnaxion and Orgo integrations are production-ready.
- No real VPS Tandem deployment implied by the 2026-09-21 local tests.
- `accepted` does not mean `succeeded`; terminal receipts and reconciliation remain required.

**Source:** `docs/status/2026-09-21-konnaxion-orgo-ik-e2e-qualification.md`, `docs/2-Technical-Reference/40-integration/orgo-konnaxion/index.md`, and `docs/status/current.md`. See [Interaction Kernel](Integration-Interaction-Kernel) and [Tandem VPS](Integration-Tandem-VPS).
