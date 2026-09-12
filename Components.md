# Components

This page is a map of the ecosystem’s components, their responsibilities, and how they fit together. It is intentionally **not** a node spec and does **not** restate Kristal artifact schemas.

## Planes (system at a glance)

- **Control plane:** Orgo (governance, orchestration, audit)
- **Truth plane (canonical):** Kristal (Exchange + Runtime Pack)
- **Resolution plane:** SenTient (Claim-IR → Resolved Claim-IR)
- **Distribution + interface / civic decision plane:** Konnaxion (verify/activate/rollback; offline delivery + navigation; eThikos deliberation/decision handoff)
- **Articulation plane:** Architect (Strategy + Render; deterministic outputs + trace)
- **Execution plane:** SwarmCraft (governed execution + telemetry)
- **Trust + impact plane (optional):** EkoH (signals/ledger; never mutates canon)

## Where components sit in the lifecycle

```mermaid
flowchart LR
  A[Chokmah<br/>Ingest + provenance] --> B[Binah<br/>Blueprint planning]
  B --> C[SenTient<br/>Resolve ambiguity]
  C --> D[Kristal<br/>Compile canonical truth]
  D --> E[Konnaxion<br/>Distribute + verify + activate]
  E --> F[Malkuth<br/>Runtime query/serve]
  F --> G[Architect<br/>Render with trace]
  G --> H[SwarmCraft<br/>Execute governed tasks]
  H --> I[Feedback -> Orgo<br/>New governed work]
````

## Component index (what to read next)

| Component               | What it does (high-level)                                                                                                    | Wiki page                                                            |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **Orgo**                | Enforces stage order + hard gates; records operational evidence; drives releases/rollbacks                                   | [Components-Orgo](Components-Orgo)                                   |
| **Chokmah**             | Ingest boundary: turns raw inputs into immutable, provenance-pinned snapshots                                                | [Components-Chokmah](Components-Chokmah)                             |
| **Binah**               | Planning: converts mandate + available inputs into an auditable Blueprint (what will be built and how)                       | [Components-Binah](Components-Binah)                                 |
| **SenTient**            | Resolution: produces explicit, deterministic resolution outputs while preserving ambiguity when needed                       | [Components-SenTient](Components-SenTient)                           |
| **Kristal + Daat**      | Truth compilation + bridge: compile canonical Exchange + Runtime Pack; enforce pinned Kristal contracts at boundaries        | [Components-Kristal-and-Daat](Components-Kristal-and-Daat)           |
| **Konnaxion + Malkuth** | Distribution/runtime plus Konnaxion/eThikos decision handoff: verify-before-activate, deterministic runtime, and direct governed decision delivery to Orgo | [Components-Konnaxion-and-Malkuth](Components-Konnaxion-and-Malkuth) |
| **Architect**           | Strategy + Render: propose governed work; render deterministic user-facing outputs with trace and “no new facts”             | [Components-Architect](Components-Architect)                         |
| **SwarmCraft**          | Execution: runs governed tasks, emits telemetry, does not mutate canonical truth directly                                    | [Components-SwarmCraft](Components-SwarmCraft)                       |

## Boundaries (what crosses between components)

kOA components exchange **typed artifacts**, not implicit state. The main pipeline carries (by type): input snapshots, claim proposals, resolution outputs, validation evidence, canonical truth artifacts, derived runtime packs, render outputs with trace, and kOA operational artifacts (cases/tasks/records).

## Where the detailed contracts live

* Component-level interfaces and responsibilities: see the component pages listed above
* kOA-owned operational artifacts: see [Artifacts](Artifacts)
* Kristal artifact contracts/schemas: see [Kristal v4 integration](Integration-Kristal-v4) (pinned references; not duplicated here)




## Cross-system effects

Konnaxion/eThikos can hand an authoritative decision directly to Orgo, where it becomes governed Signal/workflow/Case/Task state. UCKK is optional publication/diffusion for this path, not a mandatory relay.

When Orgo requests a durable effect in another component, use an explicit provider integration. The requesting system records the operation and delivery state; the provider owns its own mutation. See [Integration — Orgo ↔ Konnaxion](Integration-Orgo-Konnaxion).
