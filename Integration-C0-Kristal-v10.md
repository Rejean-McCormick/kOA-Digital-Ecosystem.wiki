# C0 coordination, semantic v9 and GitHub-hosted draft v10

**Evidence classification:** local owner-snapshot reconciliation from 2026-10-08 and 2026-10-12, *not* verified remote HEAD, deployment, publication or a new canonical contract set. C0 is a cross-system **coordination register**, not an orchestration/runtime service.

## Two lanes

1. **Frozen v6 lane:** Kristal Standard `6.0.0` + IK v2 + UCKK, with historical EncyKlopedia v1 handoff. Preserve this contract unchanged.
2. **Newer coordination lane:** owner snapshots describe semantic v9 state and v10 GitHub hosting/read surfaces; hosted state does not create a new semantic authority. The `encyk.source-evidence-handoff/2.0.0` proposal has a different receiver (Médiathèque) and does not silently replace v1 in the historical projection.

## C0 gates reported in the repository

| Workstream | Documented component | Unresolved gate |
|---|---|---|
| C1 | Zoology v9 state, v6 payload and draft v10 tooling | Independent qualified v10 read surface and exact input evidence |
| C2 | Manager/Bootstrap sync and publishing contract families | Fully verified checkout and per-Kristal authorization gate |
| C3 | `kristal-public` Zoology content | Collection index, qualified immutable publication and scoped approval |
| C4 | Konstellation Light / hosted navigator | Verified Zoology import and automatic postrelease rebuild |
| C5 | Kompiler/Integration Pack bridge | Exact current bridge compatibility and Context Pack |
| C6 | EncyKlopedia v2 → Médiathèque | Actual receiver receipt, idempotent replay/rejection and migration mapping |

Konstellation navigates fleets and selected concepts. **Manager** owns actual instance inventory and read-surface synchronization. **Arketype** owns design-only templates. **Kompiler** consumes read surfaces; none of these become publication or Kristal validation authority by being listed together.

## Publishing policy is not authorization

A general policy may allow later automatic *independently qualified* revisions after the first explicitly scoped per-Kristal authorization. **The Zoology-specific first authorization remains open** in this snapshot. Public GitHub existence, a local successful test or a manifest hash must not be presented as publication permission.

**Repository references:** `docs/2-Technical-Reference/40-integration/orchestration-c0/README.md`, `docs/2-Technical-Reference/40-integration/kristal-v10-alignment/README.md`, `docs/status/current.md`, and their accompanying JSON registers.
