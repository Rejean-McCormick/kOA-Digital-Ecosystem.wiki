# Integration — Orgo ↔ Konnaxion

The target direct protocol between Konnaxion and Orgo is the **Interaction Kernel (IK)**.

## Konnaxion → Orgo

A finalized Konnaxion DecisionRecord may be handed to Orgo through:

`governance.decision.execute/1.0.0`

The DecisionRecord remains Konnaxion-owned. Publication does not by itself imply execution; the Profile and governance authority context express execution intent.

## Orgo → Konnaxion

Operational impact/accountability publication maps to:

`accountability.impact.publish/1.0.0`

Orgo uses its IntegrationOperation/outbox reliability mechanisms. Konnaxion remains owner of Konnaxion persistence and authorizes its own state transition.

## Implementation status

Historical Orgo→Konnaxion bridge evidence exists, but current Konnaxion canonical documentation does not claim the full external adapter set as active/conformant. The direct finalized DecisionRecord→Orgo path remains migration/conformance work.

See [Interaction Kernel](Integration-Interaction-Kernel) and [Status](Status).
