# Ecosystem artifacts

Artifacts remain authoritative at their owning system/component.

| Family | Owner | Examples |
|---|---|---|
| Civic/governance | Konnaxion | DecisionRecord, consultations, readings |
| Operational/work | Orgo | Signal, WorkflowVersion, Case, Task, IntegrationOperation |
| Acquisition/evidence | EncyKlopedia | source snapshots, provider evidence, referent candidates, corpus-harvest handoff |
| Epistemic/reference | Kristal | Referent Registry, Structured Epistemic State, Working Exchange, Validation Report, Authority Recognition, Reference Exchange, Reader Policy, Runtime Pack manifest |
| Consumer projection | UCKK / Univers-Cité or other consumer | projection manifest, Moodle materialization, derived glossary/chronology/media view |
| Platform release | kOA-Linux | Release Set; registered channel/artifact contracts; lifecycle receipts |
| Runtime Pack local state | `kristal_runtime` | verification record, active Runtime Pack record, activation/rollback receipts, runtime health |
| Privileged node lifecycle | kOA Node Agent | privileged-operation/activation/recovery receipts under its contract |
| Presentation | Koali Spaces | Space definition, presentation/runtime registration, surface descriptors and Space lifecycle state |
| Cross-system reference | source + adopted integration contract | ArtifactRef, ExportManifest or equivalent source-owned references |
| Ecosystem build evidence | kOA integration layer | Build Record, when used as non-authoritative correlation/reproducibility evidence |

## Authority-preserving layers

> Source: `docs/1-Overview/Artifacts.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Authority-preserving knowledge layers

```text
1. Acquisition evidence
   source/provider-owned facts + EncyKlopedia immutable handoff
       ↓
2. Kristal v6 knowledge artifacts
   referents, assertions, valuations, applicability, roles, validation/recognition
       ↓
3a. Runtime/query materialization
    Runtime Pack / derived indexes / read models

3b. Consumer projection
    UCKK / Moodle / glossary / media presentation
```

Layers 3a/3b are derived and rebuildable. Neither becomes a second source of epistemic truth.

### Operational source state

Mutable product state remains product-owned. When knowledge is derived from it, the boundary uses an immutable source export/evidence reference with provenance rather than dual-writing the same record into Kristal.

## Authority rule

```text
source evidence        != epistemic artifact
Kristal artifact       != consumer projection
consumer projection    != second epistemic canon
Runtime Pack state     != platform Release Set
presentation artifact  != business authority
```

## Release Set

Digital Ecosystem uses the **kOA-Linux Release Set** as the platform release compatibility artifact rather than inventing a competing Release Record authority. Release Sets bind tested-compatible versions across independent `system`, `services`, `governance` and `knowledge` channels.

## Runtime Pack activation state

Digital Ecosystem does **not** define a new authoritative Runtime Activation State for kOA-Linux. The active Runtime Pack state is owned by `kristal_runtime`; privileged node operations can be executed by kOA Node Agent where the active profile requires them.
