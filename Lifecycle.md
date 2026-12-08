# Distinct kOA lifecycles

kOA does not collapse operational execution, epistemic validation, public publication, host activation and presentation composition into one lifecycle.

## Cross-system interaction and presentation

> Source: `docs/1-Overview/Lifecycle.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Cross-system interaction

Where Interaction Kernel is adopted:

```text
sender-owned state
→ explicit versioned Profile
→ receiver authentication/authorization/admission
→ receiver-owned mutation/read
→ Receipt / Event / QueryResult
→ reconciliation
```

### Koali Space lifecycle

```text
Space definition
→ application/module admission
→ runtime registration/readiness
→ Space activation
→ surface resolution/rendering
→ rollback/deactivation
```

Koali Space activation is presentation lifecycle state and is not Runtime Pack activation.

## Qualified Konnaxion → Orgo local work path

```text
Konnaxion final DecisionRecord
 → IK governance.decision.execute/1.0.0
 → Orgo Signal / Workflow / Case / Task
 → durable IK accountability.impact.publish/1.0.0
 → Konnaxion-owned impact state
```

The **2026-09-21** E2E record qualifies this local boundary; production deployment remains separately gated.

## Knowledge path (frozen v6 baseline)

```text
EncyKlopedia evidence + referent candidates
 → Da'at mapping / ACL
 → Kristal v6 typed state, validation, recognition and Reader Policy
 → IK artifact-ready v2.0.0 (per adopted profile)
 → rebuildable UCKK/Univers-Cité projection
```

Compilation, validation, recognition, publication and runtime activation are **different** transitions. The older v5 Working/Reference Exchange model is archived in [Kristal v5 history](Integration-Kristal-v5). v9 semantic / draft v10 hosted publication work is tracked [separately](Integration-C0-Kristal-v10).

## Runtime Pack activation on kOA-Linux

```text
candidate → knowledge channel / Release Set compatibility
 → kristal_runtime integrity/compatibility verification
 → eligible active Runtime Pack state + receipts
 → optional narrowly authorized Node Agent host transition
 → health, rollback receipts and last-valid restoration where required
```

## Presentation lifecycle

```text
Koali Space manifest → application admission → registration/readiness
 → Space activation → routing/rendering → rollback/deactivation
```

**Space activation ≠ Runtime Pack activation.** [Selected Tandem VPS](Integration-Tandem-VPS) is a *different* target profile, currently not qualified as deployed.
