# Skope and Ékole — documented local scope, unqualified cross-system handoff

> **Target design:** Start from [FC-01 research](FC-01-research-and-acquisition), [FC-10 educational design](FC-10-education-design) and [FC-11 learning delivery](FC-11-learning-delivery). This earlier component view remains useful for dated local observations.

This page summarizes owner-repository snapshot evidence recorded in `docs/1-Overview/Components-Skope-and-Ekole.md` and `docs/2-Technical-Reference/40-integration/skope-ekole/index.md`. Neither tool is an alternative source of canonical Kristal truth.

## Domain-specific boundary notes

> Source: `docs/1-Overview/Components-Skope-and-Ekole.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Kristal Iroquoiens — independent working model

- **Owner:** `Kristal-Iroquoiens-Working`, separate from Skope.
- **Owns:** editorial seed `Q110654499`, recipes, source archives, axes, candidate mappings, cultural review rules and separate working/canon areas.
- **Relationship:** invokes Skope with `--db` and an external `--recipe`. No Skope code is copied and the generic UI is not coupled to the Iroquoian project root.
- **Status:** non-canonical project; synthetic demonstration; extraction from the user’s `D:` clone is not established.

### Iconik

[Iconik](https://github.com/Rejean-McCormick/Iconik) is an independent visual asset studio, not an Ekole-only application. Its local v0.2 workflow supports concept catalogs, editable compositions, image import, Replicate FLUX.2 generation, version review, approval and WebP export. Konstellation Light and Full share an approved sidecar; Ekole has specialized workflows, while Encyk currently has a generic export adapter. Receiving owners decide whether to adopt assets. See the Iconik integration boundary (`docs/2-Technical-Reference/40-integration/iconik/index.md`).

## Skope

A generic Python/SQLite working-scope explorer for supported Wikibase JSON exports. It supports local selection/review, branch-depth filters, convergence candidates and noncanonical working ZIP exports. The Iroquoian seed/recipe and cultural review belong to the **separate** `Kristal-Iroquoiens-Working` project, not the generic Skope repository. Evidence is a local prototype and synthetic fixture; real user `D:` data and v9/v10 E2E qualification are **not established**.

## Ékole

A Québec primary-school workspace/teaching projection application. The snapshot describes **202 authoring stubs**, a derived pedagogical graph, Core/Élève/Enseignant views, an OpsConsole and a candidate `moodle-plan`. This does **not** mean 202 qualified v9 states, published v10 collections or live Moodle writes.

## Boundaries and local ports

- Skope exports and proposes; EncyKlopedia/Da'at/Kristal own custody, mapping and validation if a future reviewed handoff is admitted.
- No implemented or qualified direct **Skope → Ékole** API/handoff is evidenced here.
- Local defaults: Ékole Core `127.0.0.1:8765`; Enseignant **or** OpsConsole `127.0.0.1:8766` (collision if both at defaults); Skope `127.0.0.1:8767`.
- Local ports are not registered cross-product discovery contracts.

See [C0/v10](Integration-C0-Kristal-v10), [Status](Status) and repository `docs/2-Technical-Reference/40-integration/skope-ekole/local-ports.md`.

## December 8 — Kamel and Inkuisite

Two additional owner identities are registered outside the unchanged 55-role target baseline. Kamel owns modular cards/decks; Inkuisite owns independent competency examinations and source results (Ekole-first, future UCKK host and standalone). CertifiKation is the target multisource results registry, not the source grading authority. No adopted runtime handoff or architectural admission follows from registration. See [Components](Components) and the [C0 coordination supplement](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/2-Technical-Reference/40-integration/kamel-inkuisite/README.md).
