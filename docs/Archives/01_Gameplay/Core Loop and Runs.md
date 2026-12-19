---
tags: [pawny-meadows, gameplay, core-loop]
status: confirmed-design-with-open-details
updated: 2026-10-11
---
# Core Loop and Runs

## High-level cycle — CONFIRMED DESIGN

1. **Prepare at Pawniolis:** Select an army using unlocked classes and available slots.
2. **Enter forest:** Move The Pawn while companions travel with him.
3. **Survive encounters:** Units fight automatically; The Pawn repositions and avoids direct threats and marked attack zones.
4. **Gather:** Collect wood, gold, meat, and items as opportunities arise.
5. **Return to town:** Spend earnings to restore/upgrade buildings and prepare another run.
6. **Repeat:** Progress toward coronation and ultimately full town development.

This is a **design rhythm**, not a finalized encounter/room state machine. [[The Pawn - Player Actions]] · [[Combat Enemies and Telegraphs]] · [[Resources and Items]] · [[Town Buildings and Upgrade Rules]].

## Conceptual flow diagram (unresolved branches labeled)

```mermaid
flowchart TD
    A([Pawniolis]) --> B[Choose starting army]
    B --> C[Begin forest run]
    C --> D[Explore / position Pawn]
    D --> E{Encounter}
    E -->|Enemies| F[Allies auto-fight; Pawn avoids danger]
    E -->|Resources / items| G[Pawn gathers / collects]
    E -->|Area clear| H{Continue or leave? - exit rules TBD}
    F --> I{Pawn alive?}
    I -->|Yes| H
    I -->|No| J[Defeat; resource rules TBD]
    G --> H
    H -->|Continue| D
    H -->|Leave| K[Return with resources - rules TBD]
    K --> L[Build / upgrade Pawniolis]
    J --> A
    L --> M{Town coronation milestone?}
    M -->|First time, yes| N[Pawn crowned King]
    M -->|No / already crowned| A
    N --> A
```

**Caution:** “Continue or leave” is an illustrative placeholder; neither the option to leave at will nor a mandatory return rule has been confirmed. It signals a design gap, not a player feature.

## Intended structure — PLANNED

- Forest areas/rooms with randomized encounters; deeper areas bring tougher dangers and better resources.
- The original small prototype target was **five looping rooms** with randomized enemy spawns. Current revised MoSCoW lists a short multi-room sequence as **Should Have**, rather than first-day requirement.
- A possible final boss is a potential later capstone, **not** the story-ending condition.

## OPEN — avoid making up rules

- Are runs timed, room-count bounded, boss-ended, or manually exited?
- What counts as a cleared room? Are doors/exits locked during combat?
- Which resources survive death? Can death remove troops permanently?
- How are resources/items stored and used during a run?
- Are enemy encounters scripted, seeded, procedural, or hybrid?

See [[Open Questions]] and [[MVP Scope and Milestones]].
