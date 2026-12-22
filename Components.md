<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Référence transversale des responsabilités et parcours; registre C0 des dépôts, pas propriétaire d’un moteur linguistique. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# Components — final-system ownership overview

> Read the [55-role target portfolio](Final-Portfolio), [final architecture](Final-Architecture) and [ecosystem guide](Ecosystem-Guide) first. This legacy component map retains earlier owner contracts for scoped implementation compatibility; it is not the complete current inventory.

| Component | Owns | Does not own |
|---|---|---|
| **Konnaxion** | civic/public state, DecisionRecord, readings, product state | Orgo work state, Kristal epistemic state, Runtime Pack active state |
| **Orgo** | Signal, Workflow, Case, Task, IntegrationOperation, outbox/reconciliation | Konnaxion civic outcomes, Kristal recognition, host privilege |
| **Skope / integrated EncyK** | Research scopes, provider acquisition candidates and noncanonical packages | Source custody, Kristal canonical validation, public release authority |
| **Médiathèque** | Source, snapshot and representation custody with integrity receipts | Semantic recognition and automatic publication |
| **EncyKlopedia** | Read-only encyclopedic navigation and presentation | Source acquisition authority, Kristal validation or source-custody ownership |
| **Da’at** | external integration, mapping and ACL; IK on its internal face | source operational state, Kristal core authority semantics |
| **Kristal** | Referent Registry semantics, Structured Epistemic State, Working/Reference Exchange, validation, recognition, Reader Policy, Runtime Pack semantics | source acquisition, product operational state, consumer materialization |
| **UCKK / Univers-Cité** | scoped consumer projections, Moodle/campus state, derived glossary/media presentation, local learning state | Kristal assertions/referent authority, Konnaxion civic state, host privilege |
| **kOA-Linux** | platform profiles, trust/policy/resources, artifact admission, release channels, lifecycle contracts | subsystem business semantics |
| **`kristal_runtime`** | Runtime Pack verification/compatibility state, active Runtime Pack record, activation/rollback receipts, runtime health | governance policy, resource scheduling, host privilege, workflow state |
| **kOA Node Agent** | narrow node-local privileged lifecycle/activation/recovery operations | release authority, epistemic authority, business authority |
| **Koali Spaces** | optional presentation composition, routing, shell, Space activation and admitted surfaces | product business authority, Kristal authority, host privilege |
| **Interaction Kernel** | internal interaction envelopes/Profile/reliability semantics where adopted | participant state; universal transport authority |
| **SemantiK Architect** | language planning/realization and declared language-runtime contracts | civic/workflow/epistemic authority |
| **SenTient** | candidate extraction/resolution/reconciliation | reference recognition or activation authority |

## Additional product and platform boundaries

> Source: `docs/1-Overview/Components.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### kOA-Linux composition

kOA-Linux is the operational composition root for selected profiles. Independent applications remain removable and independently authoritative. Hosting a subsystem does not transfer its domain authority to kOA-Linux.

### Additional mapped applications (not core authority owners)

| **Skope** | Local Wikidata selection/scope recipe and noncanonical working export | Kristal epistemic authority, EncyKlopedia source-custody authority, platform admission |
| **Ékole** | Pedagogical authoring, catalogue, learner/teacher/operations local surfaces and derived projections | Kristal v9/v10 qualification, global source acquisition, live Moodle authority without an explicit bridge |

For evidence, local port overlap and candidate handoffs see [Skope & Ékole](Components-Skope-and-Ekole).

### LattiK (proposed, additional repository)

[LattiK](https://github.com/Rejean-McCormick/LattiK) derives sparse, recursive navigation maps from observed relationships. It does not own source acquisition, canonical assertions, proof, or publication. EncyK is the first intended consumer; later Kristal navigation is a separate use case. See coordination and qualification gates (`docs/2-Technical-Reference/40-integration/lattik/README.md`).

### Katalyse — 2026-11-30 coordination supplement

Katalyse owns specialized working execution and candidate consolidation, not Keen Konnect project state, canonical artifact admission or reference publication. C0 return loop (`docs/2-Technical-Reference/40-integration/katalyse/README.md`).

## No global control plane

No system automatically controls every ecosystem transition. Acquisition, workflow, epistemic state, consumer projection, release coordination, Runtime Pack active state, privileged host operations and presentation state remain separate ownership domains.

See [Knowledge acquisition and projection](Knowledge-Projection).

## A19.2 — Internal interaction scope (2026-12-03)

C0 coordinates architecture and existing registries. Interaction Kernel is the shared
internal interaction infrastructure where a versioned inter-component exchange is
needed; it is not a universal transport or mandatory proxy. Daat is the external
integration infrastructure, hosted within kOA, and uses the appropriate IK contracts
on its internal face. Both retain autonomous repositories, owner contracts and
release cycles. No new registry, submodule or orchestration service is introduced.

The historical EncyKlopedia → Daat → Kristal path remains documented as a historical
lane, not a current internal qualification obligation. The operator has decided to
defer the two historical required relations pending actual external integration.
Apply this decision explicitly in the existing local boundary review (DEFERRED,
required unset); preserve the previous registry and reports. Do not defer other
relations by name or infer a replacement route.

The Framework 11.0.0-draft.4 and Integration Pack 0.3.0-alpha.1 snapshots match all
13 entries of the Pack's Framework pin. The existing read-view tool and its local
fixtures passed 13 tests (seven exercise the supplied Framework). This is local
source compatibility evidence, not a deployment or release claim. EncyK V9
9.0.0-dev.6 contains a private `encyk.v9.private-projection/1` export with Kristal
partner intent and 11 matching vendored Framework v11 schemas. Its native
acquisition produces private DRAFT assertions; it does not grant canonical
admission or publication. No Pack read-view consumer or Kristal admission adapter
is established by this V9 archive. Earlier EncyK read-only preflight evidence
must not be transferred to V9. Wait for the V9 owner to stabilize the intended
interface, then test the exact producer and consumer. Do not invent IK profiles
or insert Daat into a wholly internal native handoff.

The internal priority remains the reviewed Konnaxion–Orgo IK roundtrip. Recompute
A18 and A19 after any boundary decision; prior reports remain historical. The
product version stays 6.0.3; neither an internal nor a global qualification is
asserted.

## Additional owner registration — December 8, 2026

[Kamel](https://github.com/Rejean-McCormick/Kamel) and [Inkuisite](https://github.com/Rejean-McCormick/Inkuisite) are recorded as additional owner identities, outside the 55-role / 24-chain / 26-boundary target baseline. Kamel owns modular card/deck composition and traceable artifacts. Inkuisite owns competency examinations, grading, review, local source results and feedback; Ekole retains curriculum/learning authority. Standalone Inkui remains independent of the future UCKK host and the target CertifiKation registry.

CertifiKation is intended to accept authorized multisource results, not to overwrite source records or act as the exclusive exam provider. Recognition, competency projection and certification remain separate decisions. No adopted wire contract, GitSink enrollment, baseline change or qualified runtime handoff is established. See the [owner coordination supplement](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/2-Technical-Reference/40-integration/kamel-inkuisite/README.md) and the additional repository inventory. The Kamel and Inkui owner code is not included in the December 8 snapshot supplied here; their source evidence is reported by C0, not independently rechecked.
