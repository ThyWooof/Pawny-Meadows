---
tags: [pawny-meadows, mvp, scope]
status: agreed-initial-scope
updated: 2026-10-11
---
# MVP Scope and Milestones

## What the first MVP must answer

> **Is moving a vulnerable Pawn while a small autonomous army follows and fights enemies enjoyable and technically reliable?**

This is deliberately **not** a miniature copy of the whole game. It should be a useful foundation for the later Alpha. The user expressed interest in freezing/cloning a working MVP milestone before expanding systems.

## Current GitHub MoSCoW — **for the initial combat MVP only**

| Must Have | Should Have | Could Have | Won't Have (in this MVP) |
| --- | --- | --- | --- |
| Pawn movement and health/death | Short multi-room encounter sequence (target five rooms) | More than one enemy behavior | Full town progression/building upgrades |
| Small automatic army that follows and attacks | Randomized enemy spawns | Early resource-gathering interaction | Coronation/narrative ending |
| At least one enemy that fights the army | Pawn-targeting enemy and readable danger-zone attack | Additional troop roles / effects | Complete forest biome, all classes, full endgame |
| Basic encounter completion/restart | Minimal HUD (health and unit count) | Basic sound feedback | Mid-run troop recruitment |

**Interpretation:** `Should Have` is desirable in this specific milestone but may come after proving the basic encounter. The original One Page GDD had five rooms as part of MVP focus; the revised GitHub README intentionally lowered the urgency.

## Technical slice leading into MVP (working plan, not a deadline)

1. Pawn movement + testing island + follower formation **already prototyped**.
2. Create/adjust a usable combat arena and navigation around water/obstacles.
3. Prototype an enemy that detects/chases/attacks.
4. Enable Warrior melee auto-combat.
5. Enable Archer ranged auto-combat.
6. Introduce Pawn health/damage/death and an encounter completion/restart condition.
7. Test readability and fun; optionally add Pawn-hunter, telegraph, HUD, rooms, spawns.
8. Preserve an MVP snapshot and develop later larger Alpha separately if practical.

These steps express prior planned next work; exact order can change with debugging. **Do not assign arbitrary dates**, especially under study workload. Mari expressly encouraged avoiding burnout.

## Explicitly outside first combat MVP

- Full castle/house/class-building progression and resource economy.
- The citizen overthrow/coronation scene and endgame.
- All unit classes, complex enemy variety, complete biome and boss.
- Mid-run troop recruiting.

## Next larger-game work, not yet scoped in detail

Town rebuilding, resource gathering, meaningful loadouts, randomized forest rooms, multiple classes, more enemy behaviors, more progression milestones, full narrative endpoint and replayable post-completion runs.

See [[Implementation Status]], [[Risks and Development Priorities]], [[Open Questions]].
