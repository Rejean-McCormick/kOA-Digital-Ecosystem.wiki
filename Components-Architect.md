# Architect

> **Version note:** references to Kristal v5 below describe the historical integration profile. The frozen v6 alignment and later C0/v10 coordination are documented separately in [Kristal v6](Integration-Kristal-v6) and [C0 / v10](Integration-C0-Kristal-v10).

Architect is an **articulation/planning/rendering capability**. It transforms eligible knowledge and operating context into plans or user-facing representations without inventing new factual claims.

## Konstellation consumption boundary

> Source: `docs/1-Overview/Components-Architect.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Consommateur Konstellation

Le profil candidat `konstellation-explorer-1` décrit la présentation structurée des explorations. Voir le contrat d’intégration (`docs/2-Technical-Reference/40-integration/konstellation/index.md`). Son activation exige un RuntimeSet qualifié; l'application cliente ne publie pas ses propres grammaires.

## Kristal v5 input rule

Architect is no longer defined as consuming “validated canonical truth only”. Eligibility is governed by the active **Reader Policy**.

A Reader Policy may permit, for example:

- reference-only material;
- validated material;
- high-certainty material;
- research views containing Working, disputed or low-certainty material;
- creative/symbolic corpora with their classifications intact.

Architect must preserve visible epistemic distinctions such as source artifact status, assertion status, certainty, validation status, `validated_as`, authority channel/scope and disagreement state.

## Boundary

Architect may summarize, plan, render and propose. It must not create authority recognition or silently convert a hypothesis/disputed claim into a fact. New knowledge claims return through an appropriate governed knowledge path.
