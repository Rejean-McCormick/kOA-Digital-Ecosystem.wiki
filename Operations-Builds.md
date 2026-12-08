# Build operations

> **Scope note:** any `Working Exchange` / v5 terminology on this page is a historical lifecycle illustration, not a claim that v5 is the latest Framework contract. Consult [frozen v6](Integration-Kristal-v6), [C0/v10](Integration-C0-Kristal-v10) and [current status](Status) for qualification gates.

This frozen integration lane uses **Build Record v2** and Kristal v6 semantics. The final system and v11 target remain separate from this pinned lifecycle.

## Knowledge build sequence

A Profile may use:

```text
native/source input
  -> Kristal State
  -> Working Exchange
  -> validation/review
  -> authority recognition
  -> Reference Exchange
  -> Runtime Pack
```

Claim-IR/Resolved Claim-IR may appear when an extractor/resolver Profile requires them.

## Gates

Compilation, validation, recognition, publication and activation use separate stage-specific gates. Record each status and enforce the gate appropriate to the requested transition:

- compile eligibility;
- reference eligibility;
- publication eligibility;
- distribution eligibility;
- activation eligibility.

A production kOA policy can require validated/recognized Reference material before release or activation while still retaining a Working Exchange for diagnosis/review.

## Build evidence

Record exact dependency pins, input refs/digests, deterministic tool/profile versions, Working/Reference output refs, Validation Reports, Authority Recognition refs, Runtime Pack refs and reason codes.
