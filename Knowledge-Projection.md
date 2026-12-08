# Knowledge acquisition and consumer projection

> **Compatibility-only view:** The EncyKlopedia acquisition role below belongs to a frozen older contract lane. For the final system Skope/EncyK handles research, Médiathèque owns custody, and EncyKlopedia is a read-oriented consumer. See [FC-01 to FC-06](Functional-Chains), [Final Architecture](Final-Architecture) and [Implementation Status](Implementation-Status).

No knowledge handoff collapses **acquisition**, **epistemic validation/recognition**, **transport** or **consumer read surfaces** into one authority.

## Frozen v6 / IK v2 / UCKK contract lane

```text
EncyKlopedia acquisition evidence and referent candidates
   encyklopedia.corpus-harvest-handoff/1.0.0  (historical pinned lane)
       ↓
Interaction Kernel kristal.build.request/2.0.0
       ↓
Da'at mapping / ACL → Kristal Standard 6.0.0
                      Referent Registry 1.0.0
       ↓
Interaction Kernel kristal.artifact.ready/2.0.0
       ↓
UCKK uckk.univers-cite-projection/1.0.0
       ↓
Scoped, rebuildable Moodle / glossary / educational presentation
```

The frozen identity uses pinned manifest/core-contract digests. It is **not** a declaration that Framework v6 is the current release or that all hops are production-proven. The previous wiki v5 RC / `1.1.0` description is preserved in [Kristal v5 history](Integration-Kristal-v5) and [2026-09-28 snapshot](Status-2026-09-28).

## Historical v6 lane ownership (not final-system authority map)

- EncyKlopedia: provider resolution, immutable source evidence, provenance and referent candidates; **not** truth validation.
- Da'at: mapping and ACL at the receiving Kristal-native boundary; **not** source or Kristal semantic authority.
- Kristal: referent identity, typed state, validation, recognition, Reader Policy and controlled actionability semantics; **not** Orgo execution authority.
- UCKK/Univers-Cité: scoped consumer projections, local pedagogy/campus/Moodle state and derived views; **not** Kristal canon.
- IK: selected cross-system Profile transport; **not** participant-state ownership.

A glossary, chronology, media index or primary navigation lens is a **derived projection**, not a parallel ecosystem-wide ontology. External identifiers (Wikidata, Gutenberg, VIAF) are references/providers, not automatic source authority.

## Later, separately qualified owner interfaces

The C0 register distinguishes EncyKlopedia `0.12.0` **`encyk.source-evidence-handoff/2.0.0` → Médiathèque** from the frozen `encyklopedia.corpus-harvest-handoff/1.0.0` path; a real receiver handoff and replay/rejection tests are still unqualified. Semantic v9 commitments and draft v10 GitHub hosting/read and publication are also separately coordinated, without silently replacing v6 contracts or granting publication.

## Final-system target and December snapshot

The final-system chain distinguishes Skope/EncyK research and acquisition, Médiathèque source custody, DaaT explicit source mapping, Kristal semantic ownership, authorized knowledge release and EncyKlopedia read-oriented consumption. Framework v11 draft.4 is additive to the pinned historical lane. Private EncyK V9 projection compatibility evidence remains dated; it is not a proof of a V10 RC4 admission adapter. Do not insert DaaT into an internal native handoff absent an adopted boundary. See [Functional Chains](Functional-Chains) and [Functional-Chains-Owner-Evidence](Functional-Chains-Owner-Evidence).

See [Kristal v6](Integration-Kristal-v6), [C0 / v10](Integration-C0-Kristal-v10), and repository `docs/2-Technical-Reference/40-integration/knowledge-projection.md`.
