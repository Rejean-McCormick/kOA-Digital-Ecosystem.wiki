# Integration — External systems

External systems integrate through explicit adapters/contracts, source-owned exports/references and adopted cross-system Profiles where applicable. Shared mutable state is not an integration contract.

## Directional interchange and language tools

> Source: `docs/1-Overview/Integration-External-systems.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### UCKK directional interchange and projection

kOA-Linux defines separate `publish_to_uckk` and `import_from_uckk` contracts. They preserve source/destination authority and do not imply shared databases or background bidirectional synchronization.

Separately, `uckk.univers-cite-projection/1.0.0` defines a rebuildable consumer projection over pinned Kristal state. Moodle/campus state remains UCKK-owned; the projection does not become the epistemic canon.

### SemantiK / GF tooling boundary

GF Wordbench, SemantiK Architect, SemantiK Runtime Orchestrator, LevelUpDiag and GF Observatory retain separate ownership. Release orchestration may coordinate them through external filesystem/process contracts, but does not transfer grammar, semantic, diagnostic or observation authority.

## Safe entry patterns

- command: explicit intent to the owning receiver;
- query: read/projection without ownership transfer;
- event: fact already committed by the publisher;
- artifact: immutable/versioned content with identity/integrity/provenance;
- durable external effect: idempotency + retry/outbox + terminal reconciliation.

## Knowledge-source pattern

External knowledge providers such as Wikidata, Project Gutenberg, VIAF, Wikisource or archive services enter through source-owned discovery/acquisition flows. External identifiers are anchors for matching and provenance; they do not automatically become Kristal authority or UCKK identity.

EncyKlopedia owns the acquisition side of this boundary before Da’at/Kristal handoff.

## kOA-Linux artifact boundary

When an external artifact is adopted by kOA-Linux, use the registered artifact class/release channel and Release Set compatibility rules. Runtime Pack local verification/active state belongs to `kristal_runtime`; privileged node operations use kOA Node Agent only where required.

## Koali

External/product applications may contribute presentation surfaces to Koali Spaces through its admission/registration contracts. Presentation registration or Space activation does not grant product, policy or host authority.
