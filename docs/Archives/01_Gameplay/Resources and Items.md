---
tags: [pawny-meadows, economy, resources, items]
status: confirmed-concept-with-open-rules
updated: 2026-10-11
---
# Resources and Items

## Confirmed collection types

| Source | Resource | Confirmed direction |
| --- | --- | --- |
| Trees | **Wood** | The Pawn cuts/chops trees during expeditions. |
| Mines / rocks | **Gold** | The Pawn mines gold during expeditions. |
| Sheep | **Meat** | Hunting sheep yields meat; the precise mechanical interaction is undecided. |
| World pickups | **Items** | The Pawn collects items found during runs; item functions are undecided. |

The collection verbs are design descriptions, **not proof** of chopping/mining/hunting mechanics working in Godot.

## What resources are for — CONFIRMED

- During a run: obtain materials while exploring and surviving enemy encounters.
- Between runs: use earned materials in Pawniolis to rebuild ruined buildings and pay for upgrades, expanding the town and army capabilities.
- Resource value increases as the player explores more challenging areas (intended progression direction; precise ratios TBD).

## Relationship to other systems

- [[Town Buildings and Upgrade Rules]] — spending and unlocked capabilities.
- [[Core Loop and Runs]] — when resources are gathered and used.
- [[Art Audio and Feedback]] — planned short mining/chopping/pickup feedback Tweens.

## Specific non-decisions — OPEN

- **Sheep:** The Pawn cannot directly damage enemies. How sheep harvesting works without contradicting this rule is undecided. Do not invent a weapon/attack system to solve it.
- **Items:** No established item catalog, rarity, effect, duration, inventory model, or equipment system. Towrem's older inventory mechanics do **not** carry over by default.
- **Costs:** No prices, recipes, drop rates, or starting reserves established.
- **Death:** Resource retention/loss on failed runs is **not decided**.
- **Harvest input:** Interaction button, timing, tool use, respawn and node implementation are **not decided**.
- **World objects:** Health of trees/rocks/sheep and who does what are **not yet decided**.

No economy balancing data is implied by this document. Refer to [[Open Questions]].
