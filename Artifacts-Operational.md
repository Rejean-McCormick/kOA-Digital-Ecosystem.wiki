# Operational integration artifacts

## Source-owned evidence

> Source: `docs/1-Overview/Artifacts-Operational.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Source-owned export/snapshot

An operational owner may publish an immutable export/snapshot for knowledge compilation or cross-system processing. The export remains evidence of source state at a declared revision/digest; it does not transfer ownership of the live source record.

Da’at may transform such an export into Kristal State or another explicitly supported Kristal-native input. The resulting Kristal artifact is a new knowledge artifact with provenance back to the source export, not a replacement operational record.

## Build Record

A Build Record may remain as **ecosystem correlation/reproducibility evidence**. It must not replace Kristal artifacts, kOA-Linux Release Sets, component active-state records or lifecycle receipts.

It should keep independent statuses for compilation, validation, recognition, publication and activation and reference the owning artifacts rather than re-declaring them.

## kOA-Linux Release Set

Release Set is the platform release compatibility artifact. It binds versions across independent release channels and carries compatibility/activation metadata under the kOA-Linux contract.

Digital Ecosystem's former `Release Record v2` is deprecated as an authority. If retained for analytics/audit compatibility, it is only a projection that references `release_set_id` and owner receipts.

## Runtime Pack local state

For kOA-Linux deployments, `kristal_runtime` owns:

- Runtime Pack verification/compatibility record;
- active Runtime Pack record;
- activation receipt;
- rollback receipt;
- runtime health state.

kOA Node Agent may execute the narrow privileged host transition required by the profile. A receipt does not replace the owner component's active-state record.

## Koali Space state

Koali Space activation/rollback/deactivation belongs to Koali Spaces and is unrelated to Kristal Runtime Pack active state.
