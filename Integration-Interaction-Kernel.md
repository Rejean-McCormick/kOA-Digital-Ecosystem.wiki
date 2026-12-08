# Integration — Interaction Kernel (IK)

IK defines **versioned cross-system envelope/Profile semantics where adopted**. It neither owns participant state nor replaces kOA-Linux internal/component contract families by default. General architecture intent alone is not conformance.

## Qualified local adoption

The repository records **2026-09-21 integrated local qualification** of the direct Konnaxion↔Orgo boundary:

- `governance.decision.execute/1.0.0` — final Konnaxion DecisionRecord to Orgo governed work;
- `accountability.impact.publish/1.0.0` — Orgo durable impact/outbox to Konnaxion accountability with replay protection.

See [Konnaxion ↔ Orgo evidence](Integration-Orgo-Konnaxion). This does not certify all possible adapters or production operation.

## Frozen knowledge contracts vs proposed owner lanes

The pinned historical **Kristal v6** lane uses IK `kristal.build.request/2.0.0` and `kristal.artifact.ready/2.0.0`. The older `1.1.0` profiles are part of the [v5 RC historical record](Integration-Kristal-v5), not the present frozen v6 lane. See [Kristal v6](Integration-Kristal-v6).

C0's newer EncyK→Médiathèque handoff and v9/v10 hosting work are separately tracked proposals; their existence in a schema does **not** prove receiver integration. See [C0 coordination](Integration-C0-Kristal-v10).

## Rules

- Profiles must be explicitly accepted and versioned by participating owners.
- Da'at mediates mapping/ACL where required; IK does not turn acquisition into validation.
- Receiver-owned writes stay inside the receiver.
- Durable asynchronous effects require idempotency identities, receipts and reconciliation.

## Référence propriétaire — snapshot du 7 décembre 2026

Owner integration boundary; no automatic admission.

### Integration — Interaction Kernel

Interaction Kernel (IK) is the **selectively adopted system-of-systems protocol/Profile layer** for explicit cross-product boundaries. IK owns transport/profile semantics, not participant databases or epistemic state.

### Qualified Konnaxion ↔ Orgo profiles

- `governance.decision.execute/1.0.0`;
- `accountability.impact.publish/1.0.0`.

The qualified boundary covers durable delivery, Signal→Workflow→Case→Task execution, durable impact return, idempotent replay and divergent replay rejection. See `../2-Technical-Reference/40-integration/orgo-konnaxion/index.md` (`../2-Technical-Reference/40-integration/orgo-konnaxion/index.md`).

Source du dépôt : `docs/1-Overview/Integration-Interaction-Kernel.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
