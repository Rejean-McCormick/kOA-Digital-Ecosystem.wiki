# Integration boundaries and qualification

> **Scope notice:** This page records scoped integration evidence and compatibility lanes. The final target relationships are in [Final Boundaries](Final-Boundaries), [Functional Chains](Functional-Chains), and [Boundary Traceability](Functional-11-boundary-traceability).

kOA integrates **owner-controlled** products by explicit contracts and profiles. An ecosystem diagram is not a second implementation or release authority.

For current reading routes, use the [ecosystem guide](Ecosystem-Guide) and [dated documentary landscape](Guide-current-landscape).

## Historical v6 lane and non-equivalences

> Source: `docs/1-Overview/Integration.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Historical pinned integration layers (v6 lane)

- **Owner contracts** remain authoritative inside each product/platform.
- **Interaction Kernel** carries selected cross-system envelopes/Profiles only where explicitly adopted.
- **EncyKlopedia** hands off immutable acquisition evidence and referent candidates through `encyklopedia.corpus-harvest-handoff/1.0.0`.
- **Da’at** maps acquisition/operational inputs into Kristal-native contracts without taking source or Kristal authority.
- **Kristal** owns referent identity semantics and Kristal v6 knowledge/state artifacts; the active baseline is Standard `6.0.0` + Referent Registry `1.0.0`.
- **UCKK / Univers-Cité** consumes pinned Kristal artifacts through `uckk.univers-cite-projection/1.0.0`; Moodle/glossary/media views are rebuildable projections.
- **kOA-Linux Release Sets** coordinate compatible platform artifact versions across release channels.
- **Koali Spaces** composes presentation surfaces without taking product authority.
- **UCKK interchange with kOA-Linux** remains directional (`publish_to_uckk`, `import_from_uckk`) and does not create a shared database.
- **SemantiK / GF release integration** uses owner-preserving external contracts; sequencing does not transfer grammar, semantics or diagnostic authority.

### Key non-confusions

```text
source acquisition            ≠ knowledge validation
referent candidate            ≠ authority-recognized referent
Kristal artifact              ≠ UCKK projection state
IK Profile                    ≠ kOA-Linux internal contract unless adopted
Release Set                   ≠ Kristal validation/recognition
Space activation              ≠ Runtime Pack activation
kOA Node Agent operation      ≠ active Runtime Pack ownership
UCKK import/publication       ≠ shared database or background sync
SemantiK release sequencing   ≠ ownership of GF/SA semantics
```

See the contract map (`docs/2-Technical-Reference/40-integration/contract-map.md`) and [knowledge projection boundary](Knowledge-Projection).

### v6 actionability rule

Kristal may describe actionability, but an `automatic` classification is not cross-system execution authority. Automation still crosses the explicit owner contract and admission boundary.

## Current cross-system reading

- [Konnaxion ↔ Orgo](Integration-Orgo-Konnaxion): qualified **local** direct IK E2E (2026-09-21), while production claims remain separately gated.
- [Frozen knowledge lane](Integration-Kristal-v6): EncyKlopedia v1 handoff, Da'at mappings, Kristal Standard **6.0.0**, IK build/artifact **2.0.0**, UCKK v1 projection.
- [C0 / v10](Integration-C0-Kristal-v10): newer EncyK v2 → Médiathèque and semantic v9 / GitHub draft v10; open owner gates, no publication authorization.
- [Skope / Ékole](Components-Skope-and-Ekole): documented local features with **proposed**, unqualified cross-system adapter.
- [Tandem VPS](Integration-Tandem-VPS): target selection and local checks, not a qualified deployment.
- [Konstellation Publisher](Integration-Konstellation-Publisher): package/preflight candidate with remote deployment disabled.
- [Koali Spaces](Integration-Koali-Spaces): optional UI composition, separate Space lifecycle and no product authority.
- **kOA-Linux Release Set** coordinates compatible channel versions, but `kristal_runtime` governs active Runtime Pack state and receipts; the Node Agent performs narrowly approved privileged host work.

## Essential non-equivalences

```text
proposed / documented contract   ≠ qualified E2E integration
acquisition evidence             ≠ validation / recognition
IK Profile                       ≠ ownership of receiver state
Kristal record actionability     ≠ Orgo execution authorization
Release Set                      ≠ active Runtime Pack state
Space activation                 ≠ Runtime Pack activation
GitHub repository exists         ≠ authorization to publish content
```

The authoritative repo views are `docs/status/current.md`, `docs/2-Technical-Reference/10-system/authority-map.md`, and `docs/2-Technical-Reference/40-integration/contract-map.md`.
