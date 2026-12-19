---
tags: [pawny-meadows, town, buildings, progression]
status: confirmed-design-unimplemented
updated: 2026-10-11
---
# Town Buildings and Upgrade Rules

## The organizing principle

Pawniolis isn't only decoration: **rebuilding and upgrading its buildings is how the player grows stronger.** The buildings visible in Tiny Swords inspired this structure; however, **not every decorative asset automatically receives its own mechanic**.

## Three confirmed building functions

| Building family | Player-facing effect | Unlock / limit logic |
| --- | --- | --- |
| **Main Castle** | Governs town progression, maximum upgrade levels | E.g. to raise another building to Level 2, first raise Castle to Level 2. |
| **Dedicated troop buildings** | Each unlocks one class when restored; later upgrades increase that class's level/effectiveness | Cannot exceed the level permitted by Main Castle. |
| **Houses** | Increase the capacity of soldiers brought into each run | Building and/or upgrading houses grows slots; exact formula, counts and caps TBD. |

## Example dependency (illustrative; no exact economics)

```mermaid
flowchart TD
    R[Gather resources in forest] --> T[Return to Pawniolis]
    T --> C[Upgrade Main Castle]
    C --> B[Higher building level cap]
    T --> X[Restore ruined class building]
    X --> Y[Unlock corresponding class]
    B --> Z[Upgrade class building]
    Z --> Q[Improve class effectiveness]
    T --> H[Build / upgrade houses]
    H --> A[More army capacity]
    Y --> L[Choose pre-run loadout]
    Q --> L
    A --> L
```

This shows **dependencies**, not a rigid purchase order: whether players can restore a class building before a particular castle level is **not finalized**.

## Starting-state assumptions

- The Pawn starts with the **Knight** class available, accompanied by approximately **2–3 Knights** (provisional count).
- Other troop-class buildings begin ruined and must be rebuilt to unlock those classes.
- The town is initially struggling/broken down; upgraded buildings visually communicate recovery.
- Army size is set by house capacity, while composition uses the classes the player has unlocked.

## Town development and narrative

Town progress is what eventually leads to a citizen-led overthrow of King Pawnlon V and The Pawn's coronation. A milestone somewhere around 50–75% of total development has been discussed but **the exact trigger and formula remain OPEN**. See [[Coronation Victory and Endgame]].

## OPEN — economy and detailed rules

- What constitutes castle level / town level; maximum level.
- Whether castle also unlocks forest areas and precisely how.
- Which resource types each building consumes and in what quantities.
- How houses translate to slots and what their maximum levels are.
- Visual ruin/restoration stages and UI workflow.
- Whether individual troops gain experience (not established; buildings provide class-level progression).
- What to do mechanically with extra structures from Tiny Swords besides the main castle, houses and class buildings; **no town-defense subsystem confirmed**.

See [[Troop Classes and Loadouts]], [[Resources and Items]], [[Open Questions]].
