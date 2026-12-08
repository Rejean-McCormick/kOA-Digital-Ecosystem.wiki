# Kristal v5 artifacts — historical model

> **Historical v5 artifact model.** The pinned later ecosystem knowledge lane is [Kristal v6 + IK v2](Integration-Kristal-v6); subsequent [v9/v10 C0 coordination](Integration-C0-Kristal-v10) has separate gates. The v5 Working/Reference Exchange vocabulary here remains useful for interpreting historical records.

The historical kOA ecosystem consumed Kristal v5 artifacts without collapsing their epistemic distinctions.

| Artifact | Purpose |
|---|---|
| Referent Registry | domain-neutral stable identity layer for referents and external-ID anchors |
| Structured Epistemic State | structured epistemic state with assertions, provenance and labels |
| Claim-IR / Resolved Claim-IR | optional extractor/resolution profiles |
| Working Exchange | deterministic compiled Exchange; not necessarily validated/recognized |
| Validation Report | scoped validation decision/findings |
| Authority Recognition | scoped authority recognition decision |
| Reference Exchange | authority-recognized reference artifact for declared scope |
| Reader Policy | controls which labeled material a consumer may read |
| Runtime Pack | offline/runtime projection with explicit source artifact status |

Validation, recognition, publication and activation are separate transitions. A failed or incomplete validation does not universally mean that no Working Exchange may exist.

## Ownership and derived artifacts

> Source: `docs/1-Overview/Artifacts-Kristal.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### What belongs in Kristal

Kristal is a portable knowledge/state artifact layer, not a shared application database. It is appropriate for information that benefits from atomic identity, explicit provenance/evidence, typed measurements or states, applicability, conflict/supersession, validation/recognition, Reader Policy and reproducible content addressing.

Kristal v6 also distinguishes data roles: an official rule can be represented as `authoritative_constraint`, a captured fact as `observed_state`, an internal policy as `organizational_rule`, and a derived conclusion as `derived_state`. These roles preserve distinctions; they do not create authority by themselves.

### Actionable knowledge

`actionability` describes whether a represented action is eligible for automation, requires human review/decision, is manual/prohibited, or lacks enough information. It is intentionally not an execution API. Operational owners still mutate only their own state after admission under an explicit boundary contract.

### Derived materializations

Tables, indexes, columnar stores, read-only databases and Runtime Packs remain derived and non-authoritative. They must be tied to a source state/content digest and rebuildable from declared inputs.

## Referent rule

External identifiers such as Wikidata QIDs may be associated with a referent for matching/provenance. They do not by themselves become Kristal authority.

## Projection rule

A consumer may build a scoped application projection, glossary, chronology or media view from pinned Kristal artifacts. These are derived consumer artifacts and do not become a second epistemic canon.

For production deployment, the kOA Profile may impose stricter eligibility rules (for example recognized/reference material only). Those rules must be declared as kOA deployment policy rather than attributed to Kristal's universal compile semantics.
