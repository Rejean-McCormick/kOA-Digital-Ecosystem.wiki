# Key ecosystem repositories — documentation and diagnostics

> **Navigation only.** This wiki page summarizes two verified GitHub repository identities. The [central source inventory](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/inventory/companion-tools.v1.json) and [authority map](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/2-Technical-Reference/10-system/authority-map.md) remain primary references. Repository existence does not prove deployment, owner acceptance, or readiness.

For the broader current tooling landscape (documentation, workflow, diagnostics, audit and release boundaries), see [Evidence, diagnostics and operations](Guide-evidence-and-operations). This older two-repository view is preserved for reference.

## Toolchain and diagnostic boundaries

> Source: `docs/inventory/ECOSYSTEM_TOOLING.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### How the hinge tools relate

```text
kOA Digital Ecosystem (C0: architecture, owners, declared portfolio)
   |                            |
   | read-only architecture     | declared contracts/boundaries
   v                            v
kOA Doc Server                kOADiag
   |                            |
   | local docs/wikis           | static observations, ports, evidence
   +-- RepoSurveyor             +-- optional owner-supplied evidence exports
   |   engineering profile      |
   +-- provenance ZIP           +-- scoped reports / private Audit handoff
   |
   +-- initkoa-docs — independent public documentation portal

Kompiler — separate semantic Context Pack builder (not Doc Server ZIP export)
GitHub Audit — reads the C0 inventory / pinned graph registry
   +-- LOCAL_OBSERVE: local static scan -> local reports
   +-- OBSERVE: scheduled GitHub metadata observation -> separate reports
   +-- explicit aggregate synchronization -> Pages deployment
   +-- dated graph publication -> frozen source revisions
```

### Authority and safety boundaries

1. **C0 is the architectural coordinator:** The 55-role owner inventory (`docs/inventory/repositories.md`), authority map (`docs/2-Technical-Reference/10-system/authority-map.md`), status (`docs/status/current.md`) and target portfolio (`docs/target/PORTFOLIO.md`) remain unchanged.
2. **Doc Server is a documentation reader and exporter:** It must not infer approval or release readiness from file existence, AI context text, profile generation, or a successful ZIP export. Wiki checkouts are separate from their owner repositories.
3. **RepoSurveyor is independent:** It generates a local engineering profile and an AI navigation brief from the code. These are observations, not a release qualification or maturity score.
4. **kOADiag is an observation engine:** A static finding, a responding health endpoint, or a scoped `EVIDENCE_COMPLETE` result does not certify all ecosystem edges. Network probes are opt-in; isolated transactional test-stack execution is separately authorized and can write to test data.
5. **Kompiler is not Doc Server:** Semantic Context Packs follow Kompiler's contracts; generic documentary ZIP exports do not become Kristal authority.
6. **GitHub Audit observes without certifying:** local scans do not mutate target repositories; remote observation is read-only and runs weekly. Explicit confirmation is required for local aggregate publication to the audit repository; Pages deployment is separate. Dated graph publication pins source revisions. Doc Server and kOADiag do not silently write, promote, or rewrite historic proof. See audit operations and evidence (`docs/inventory/GITHUB_AUDIT.md`).

### Domain diagnostics — Kristal (2026-12-01)

[KristalDiag](https://github.com/Rejean-McCormick/KristalDiag) is the existing independent Kristal conformity examiner (C1), not another cross-cutting companion. The historical LevelUpDiag-Kristal 0.6.0 harness was consolidated into KristalDiag from v7. The separate local LevelUpDiag-Kristal-Navigation observes collection integrity and the Light reader without C1 authority. See the diagnostic lifecycle and authority note (`docs/inventory/KRISTAL_DIAGNOSTICS.md`) and the documentary source registry (`docs/inventory/documentary-sources.v1.json`). kOADiag remains a cross-repository observation tool; none of these observations grants publication or activation.

## Companion repositories

| Repository | GitHub source | Role | Authority limit |
|---|---|---|---|
| **kOA Doc Server** | [Rejean-McCormick/kOA-Doc-Server](https://github.com/Rejean-McCormick/kOA-Doc-Server) | Local-first browser for owner docs, separate wiki checkouts, AI documentation and RepoSurveyor profiles; provenance-aware ZIP export | Read/export UI only; no automatic certification, publishing, or owner promotion |
| **kOADiag** | [Rejean-McCormick/kOADiag](https://github.com/Rejean-McCormick/kOADiag) | Scoped cross-repository boundary, API/event, C0 port, Interaction Kernel and E2E-evidence diagnostics | Observation and explicitly approved isolated tests; no blanket production qualification |

These are **supplementary hinge tools**, not additions to the frozen 55-entry C0 canonical identity register or the 53-role target portfolio. Their GitHub repository identities were verified on 2026-11-22; exact local Git `origin` values, HEAD revisions, and deployment status were not verified by that lookup.

## Reading and evidence chain

```text
kOA Digital Ecosystem (C0 architecture, scope, owner boundaries)
    |                                         |
    | declared repository identities          | declared interfaces / evidence
    v                                         v
kOA Doc Server                            kOADiag
    |                                         |
    +-- owner repository documents             +-- scoped diagnostic reports
    +-- separate wiki checkouts                 +-- IK / port / E2E observations
    +-- RepoSurveyor engineering profiles       +-- optional private audit handoff
    +-- provenance-aware documentation ZIPs

Kompiler: independent semantic Context Pack compiler
initkoa-docs: independent public MkDocs documentation portal
GitHub Audit: independent dated public audit snapshot reader
```

## Recommended route

1. Begin with the [final-system architecture](Final-System) and [repository inventory](Repository-Inventory).
2. Read the [central companion registry](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/inventory/companion-tools.v1.json) and [tooling boundaries](https://github.com/Rejean-McCormick/kOA-Digital-Ecosystem/blob/main/docs/inventory/ECOSYSTEM_TOOLING.md).
3. Use [kOA Doc Server](https://github.com/Rejean-McCormick/kOA-Doc-Server) to navigate source documents and RepoSurveyor reports; verify freshness against each owner checkout.
4. Use [kOADiag](https://github.com/Rejean-McCormick/kOADiag) to review bounded observations and test evidence. Check actual scope, timestamp, provenance, and missing checks before drawing conclusions.
5. Refer to [implementation status](Implementation-Status), owner-supplied evidence, and manually pinned GitHub Audit snapshots for any qualification or publication claim.

**No implicit actions:** Doc Server does not run kOADiag as a certification engine; kOADiag does not publish documentation or promote historic proofs. Wiki edits do not update the central repository automatically.

## Current kOADiag navigation

See [kOADiag operations](kOADiag-Operations) for the A14 local workbench, manual controls, report access and contract discovery. This is not a replacement for owner evidence.
