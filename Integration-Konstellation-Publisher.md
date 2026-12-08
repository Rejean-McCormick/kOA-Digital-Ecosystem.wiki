# Konstellation Publisher — local candidate, no remote publication

**Recorded candidate: 2026-10-27.** The separately identified `Konstellation-Publisher` public repository and declared local root are documented in `docs/2-Technical-Reference/40-integration/konstellation/publisher.md`. The review described candidate `0.2.0-alpha.1` **local** code; it did not independently verify that this code was pushed to that remote.

## What the candidate does

- Windows source and permission preflight for Konstellation 1.x.
- Packaging based on an explicit file allowlist.
- Local Docker/Compose template and preparation/report outputs.

## What remains blocked

Remote publication is intentionally disabled. Source exactness, independent qualification, signed and authorized publication, VPS staging, TLS/Traefik routing, promotion and verified rollback are **not** implied by the local candidate, a public repository URL, or a checksum.

Konstellation's navigator role, Manager's instance-registry authority and Kristal publication authorization are separate. This page grants no GitSink, GitHub push or production activation permission.

**Primary source:** `docs/2-Technical-Reference/40-integration/konstellation/publisher.md` and `docs/2-Technical-Reference/40-integration/konstellation/index.md`.
