---
tags: [pawny-meadows, design, open-questions]
status: open-tracker
updated: 2026-10-11
---
# Open Questions — Do Not Invent Answers

> **This is a feature, not a sign of incomplete documentation.** The objective is to preserve open questions rather than accidentally canonize assumptions. Answers should be agreed by the developer and written into the matching system note + [[Decision Register]].

## Important for the next GDD/design review

| ID | Question | Current boundary |
| --- | --- | --- |
| O-01 | What **exactly** counts as 50–75% town completion for coronation? | Only the town-driven ending is confirmed; no exact percent/metric. |
| O-02 | How does a forest run end? Can the player leave at will, finish rooms, reach a boss, or use an exit? | Core loop concept confirmed; exit mechanism not. |
| O-03 | What happens to gathered resources and selected troops after defeat? | No keep/lose/permadeath decision. |
| O-04 | What is the starting **exact** army count and maximum capacity? | Around 2–3 Knights is provisional; ~10 max only brainstormed. |
| O-05 | Is **Knight** the official name of the Warrior prototype's class? | Recent GDD uses Knight, Godot follower scene is called Warrior. |
| O-06 | Which troop classes must appear in the first complete release? | Warrior/Knight, Archer, Lancer, Monk role sketches discussed, not release promise. |
| O-07 | What are the army's auto-target rules and leashing behavior? | Anchored automatic combat is confirmed; exact AI logic absent. |
| O-08 | How do sheep yield meat if The Pawn cannot attack? | Hunting exists in fiction/design, mechanism undecided. |
| O-09 | What do collectibles/items actually do? | Pickups exist as direction; no effect/inventory rules. |
| O-10 | Is there a final forest boss, and what purpose does it serve? | Possible capstone; **not** the coronation trigger. |

## Build-time and balancing questions

| ID | Question |
| --- | --- |
| O-11 | Castle maximum level, town-level formula and whether levels unlock biomes. |
| O-12 | Building costs and resource yields; number/tiers of houses; capacity formula. |
| O-13 | How to handle impossible formation destinations and long-distance separation from Pawn. |
| O-14 | Attack ranges, cooldowns, stats, target switching and death/respawn rules. |
| O-15 | Exact danger-zone shapes/warning durations with normal-walk-only avoidance. |
| O-16 | Room layout, transitions, procedural/random generation and clear-state criteria. |
| O-17 | How pickups/harvesting are triggered and what visual/audio feedback is required. |
| O-18 | How the pre-run loadout UI works, including duplicate-class choices. |
| O-19 | What mechanical purpose, if any, to give extra pack buildings/defenses. Do **not** invent town-defense battles. |
| O-20 | Exact PC/mobile/web export and controls; user-facing access on each platform. |
| O-21 | Whether a direct command or extra action ever becomes necessary in playtesting — currently explicitly **not** in core design. |

## Deferred — NOT in the initial version

- **Mid-run troop recruitment.** Could be revisited during a future update if testing justifies it.
- Full town/coronation as part of **first combat MVP**. They belong to later stages, not discarded overall.

## How to close a question

1. Discuss expected player experience and technical/scope cost.
2. Mark a specific decision in [[Decision Register]], with a date and link.
3. Edit the relevant system file; update [[Implementation Status]] only when actually built and verified.
4. Add a brief entry in [[Changelog and Review Process]].
