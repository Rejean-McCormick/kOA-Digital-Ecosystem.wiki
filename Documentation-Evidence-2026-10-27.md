# Documentation evidence and source-of-truth guide — 2026-10-27

This is a wiki **navigation page** reconciled against a local repository snapshot dated 2026-10-27. It is not evidence that any remote wiki was published or that product owner repositories have been code-audited.

## Where to validate a claim

| Question | Authoritative source in the repository |
|---|---|
| What is currently documented versus actually qualified? | `docs/status/current.md` |
| Who owns operational and epistemic decisions? | `docs/2-Technical-Reference/10-system/authority-map.md` |
| Which cross-product contracts/versions exist? | `docs/2-Technical-Reference/40-integration/contract-map.md` |
| Which Konnaxion↔Orgo boundary passed local E2E? | `docs/status/2026-09-21-konnaxion-orgo-ik-e2e-qualification.md` |
| What is the frozen Kristal v6/IK v2/UCKK lane? | `docs/2-Technical-Reference/40-integration/knowledge-projection.md` |
| What is *proposed* for C0 and draft v10 hosting? | `docs/2-Technical-Reference/40-integration/orchestration-c0/README.md`; `docs/2-Technical-Reference/40-integration/kristal-v10-alignment/README.md` |
| What is the selected Tandem target and what blocks it? | `docs/2-Technical-Reference/40-integration/tandem-vps-capsule-agent/README.md` |
| What is known about Skope/Ékole? | `docs/2-Technical-Reference/40-integration/skope-ekole/index.md` |
| What is known about Konstellation Publisher? | `docs/2-Technical-Reference/40-integration/konstellation/publisher.md` |
| How is this wiki kept in sync? | `docs/status/wiki-synchronization-2026-10-27.md` |

## Versioned history is intentional

- [Kristal v5 history](Integration-Kristal-v5) and [September 28 status](Status-2026-09-28) preserve the older RC review and unresolved immutable commit pin.
- [Frozen v6 knowledge lane](Integration-Kristal-v6) is a stable contract snapshot, not a claim to be the latest Framework release.
- [C0 / v9 / v10 work](Integration-C0-Kristal-v10) is a later, independently qualified-only-by-evidence set of proposals, not a silent rewrite of v6 contracts.

## Before publishing a wiki update

- Check each new statement against **owner** docs and exact source revision (not only a local ZIP name).
- Preserve historical dated pages. Do not replace their original contract versions.
- Require scope-appropriate test evidence for claims beyond `documented`.
- Treat all remote publishing or deployment authorization as **outside this wiki**.
- Keep wiki and root README in English; write UTF-8/LF and avoid NUL bytes.
