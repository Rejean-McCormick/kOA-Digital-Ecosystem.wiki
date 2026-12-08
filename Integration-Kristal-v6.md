# Kristal v6 — frozen knowledge projection contract

**Versioned historical alignment**, not a claim that Framework v6 is the latest repository HEAD. The canonical contract identifiers are recorded in `docs/2-Technical-Reference/40-integration/knowledge-projection-contract-set.json`; the detailed human explanation is in `docs/2-Technical-Reference/40-integration/knowledge-projection.md`.

## Historical v6 data roles and lifecycle

> Source: `docs/1-Overview/Integration-Kristal-v6.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Data roles

`record_role` lets one state distinguish authoritative constraints, observations, organizational rules, derived states, decisions, actions, reference knowledge and structural records. The role describes what a record *is*; it does not transfer system ownership.

A legal rule mapped as `authoritative_constraint` remains authoritative because of its source/authority chain, not because Kristal declares it so. An operational observation mapped as `observed_state` remains a snapshot of source-owned state.

### Actionability without authority transfer

`actionability.mode` may classify a represented action as `automatic`, `human_review`, `human_decision`, `manual`, `prohibited`, `insufficient_information`, or `not_applicable`.

This is deliberately separate from execution authority:

```text
Kristal actionability
      ↓ informs
IK / owner-specific command eligibility
      ↓ admitted by
receiving system authority + policy
      ↓
owner-local state transition
```

`automatic` therefore means “eligible for automation under the declared knowledge/policy context”; it never means “Kristal may mutate another owner's state.”

### Lifecycle

The v6 `kristal_state` carries `artifact_status` directly (`draft`, `working`, `under_review`, `recognized`, `reference`, etc.). Validation and authority recognition remain separate from artifact status. Derived Runtime Packs, indexes and consumer projections remain rebuildable materializations, not a second canon.

## Contract chain

```text
EncyKlopedia acquisition evidence + referent candidates
  encyklopedia.corpus-harvest-handoff/1.0.0
             ↓
Interaction Kernel kristal.build.request/2.0.0
             ↓
Da'at mapping/ACL → Kristal Standard 6.0.0
                        Referent Registry 1.0.0
             ↓
Interaction Kernel kristal.artifact.ready/2.0.0
             ↓
UCKK uckk.univers-cite-projection/1.0.0
             ↓
Rebuildable scoped consumer/Moodle/glossary views
```

The v6 standard is pinned by **manifest and core-schema digest identities**, not by the older v5 release-candidate Git tag. Working/reference status, reader policy, actionability, validation and recognition must remain distinguished. Actionability in a Kristal record does **not** grant cross-system operational execution authority.

## Ownership boundaries

- **EncyKlopedia** acquires and preserves evidence, not verified assertions.
- **Da'at** owns mappings/ACL and preserves origin provenance, not the source or Kristal state.
- **Kristal** owns epistemic semantics, identity, validation, authority recognition and reader policy.
- **UCKK / Univers-Cité** owns downstream derived projections and local campus/Moodle state, not canon.
- **IK** transports only the selected versioned profile; it does not become a state authority.

## Later lanes are separate

C0 records the newer `encyk.source-evidence-handoff/2.0.0` **for Médiathèque**, while later v9 semantic-state and draft v10 GitHub read/publication concerns remain distinct. Those C0 owner interfaces are not verified as E2E by this frozen chain. See [C0 / draft v10](Integration-C0-Kristal-v10) and [Knowledge acquisition & projection](Knowledge-Projection).
