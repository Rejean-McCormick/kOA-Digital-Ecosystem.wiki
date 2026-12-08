# Integration — Kristal v5 (historical RC alignment)

> **Historical reference only.** This 5.0.0-rc.3 contract assessment is superseded as the current frozen knowledge lane by [Kristal Standard 6.0.0 + IK v2](Integration-Kristal-v6). The separate [C0 / v9-v10 coordination](Integration-C0-Kristal-v10) is not a silent rewrite of this historical page.

kOA historically integrated against the frozen Kristal v5 contract baseline. Kristal remains the sole normative authority for its schemas, referent semantics and epistemic lifecycle.

## Historical v5 boundary

> Source: `docs/1-Overview/Integration-Kristal-v5.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### kOA profile rule

kOA could apply stricter deployment policies. For example, a production/reference channel could require reference-derived packs before publication or activation. Such a restriction was a kOA/kOA-Linux policy, not a Kristal core rule.

### Historical knowledge-boundary snapshot

At retirement, the v5-era acquisition/projection boundary included Referent Registry `1.0.0`, EncyKlopedia handoff `encyklopedia.corpus-harvest-handoff/1.0.0`, IK `kristal.build.request/1.1.0` / `kristal.artifact.ready/1.1.0`, and UCKK projection `uckk.univers-cite-projection/1.0.0`.

For the active boundary, use IK `2.0.0` Kristal profiles with Kristal Standard `6.0.0`; see the technical [knowledge projection boundary](Knowledge-Projection).

## Historical v5 release-candidate baseline

```text
version                  5.0.0-rc.3
status                   release-candidate contract baseline
tag                      v5.0.0-rc.3
commit                   unresolved in supplied release metadata
referent registry        kristal.referent-registry/1.0.0
knowledge-model bundle   sha256:07fe0527ab29a4b40870efdd0c9e0c67c91de919e5428047245b2a2c04f8ea98
canonicalization         kristal.v5:jcs-rfc8785 / 1
```

The supplied rc.3 metadata does not resolve an immutable commit SHA. kOA therefore treats rc.3 as a frozen contract baseline, not as proof of a completed immutable published release.

## Core model

Kristal v5 separates:

```text
artifact existence
integrity
referent identity
assertion status
certainty
validation
recognition
reader visibility
publication
activation
```

The normative structured input is **Structured Epistemic State**. Claim-IR remains an optional extractor proposal profile rather than a mandatory universal stage.

A Structured Epistemic State may compile to a **Working Exchange** before final validation/recognition. A **Reference Exchange** is a recognized reference artifact under declared authority/scope.

## Referent and domain neutrality

Referent Registry `1.0.0` provides a domain-neutral identity layer. kOA does not define a competing universal taxonomy or prescribe one primary navigation axis.

External identifiers such as Wikidata, Gutenberg or VIAF may assist matching, discovery and provenance. They do not become internal epistemic authority merely by being referenced.

## Runtime Packs

A Runtime Pack declares at minimum its source Exchange reference and `source_artifact_status`. Packs derived from working and reference artifacts are not equivalent.

Reader Policy and Query Contract determine how eligible content is exposed; they do not rewrite the underlying epistemic status. Query-oriented tables/indexes/read-only stores embedded for performance are derived and rebuildable from the referenced source artifact.

## Operational ownership rule

Orgo, Konnaxion and other products keep mutable operational state in their own stores. Knowledge compilation begins from immutable source-owned exports/snapshots and produces separate Kristal artifacts with provenance. kOA does not use bidirectional operational-DB↔Kristal synchronization as the authority boundary.

## Consumer projection rule

UCKK / Univers-Cité and other consumers may materialize scoped views over pinned Kristal artifacts. Their primary navigation lens, glossaries, media views, chronology and application/Moodle records remain derived consumer state.

See [Knowledge acquisition and projection](Knowledge-Projection).
