# Tandem Konnaxion ↔ Orgo — selected VPS deployment target

## Local educational evidence is a different qualification axis

V11 exercised the actual Kontexte → Kompose/Ékole → Akor modules and Orgo review planner on the 17 source missions: seven / 63 steps pass using a simulated Worlds scope report; ten / 29 steps fail at Kontexte safety gate. Eleven negative cases were refused; 33 Orgo Tandem unit tests passed. No Orgo_Worlds source, deployed mTLS, persistent approval, runtime admission, DB transaction or VPS was exercised. This does not discharge Lot1C or any target deployment gate.

**Operator decision: 2026-10-18.** The first target is **Linux VPS + Docker/Compose + Konnaxion Capsule Agent**, *not* an announcement that the VPS is configured, admitted or deployed. kOA-Linux is an optional separate/additional platform profile for this target.

## Planned control sequence

```text
Operator / Capsule Manager requests typed operation
           → VPS Capsule Agent (privileged policy enforcement point)
           → independently measures trusted installed ReleaseSet inventory
           → validates the signed KonnaxionDiag decision against that exact measurement
           → admits or denies the operation, fail closed
           → stages/applies/verifies/rolls back Konnaxion + Orgo per owner contract
```

The agent must **independently derive the installed measurement**; it cannot simply reuse a Manager-supplied digest or a measurement claimed inside a signed verdict. `verify-activation` checks a supplied measurement — it does not measure the host by itself. Real host privilege, data-store migrations, backups and recovery remain separately governed.

## Snapshot evidence vs open work

- **Synthetic local FakePlant IK E2E:** reported `complete=true`; no production effect implied.
- **Lot1A:** local Manager/Agent fail-closed guard, 40 targeted tests reported; remote VPS agent not updated.
- **Lot1B:** local KonnaxionDiag `4.2.5` `verify-activation`, 71 tests reported; Agent-to-PEP invocation not integrated.
- **Lot1C:** independent Agent measurement + real PEP invocation and Linux VPS negative/positive tests **pending/blocked**.
- **Production:** composite release application, rollback/recovery, human ACL and VPS qualification **not established**.

**Authoritative source:** `docs/2-Technical-Reference/40-integration/tandem-vps-capsule-agent/README.md` plus `acceptance.md`, `evidence-ledger.md`, and `deployment-profile.json`. This wiki authorizes **no** VPS action.
