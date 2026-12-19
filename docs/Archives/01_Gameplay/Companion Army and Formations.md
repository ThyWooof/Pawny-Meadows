---
tags: [pawny-meadows, gameplay, allies, formation]
status: confirmed-design-with-follow-prototype
updated: 2026-10-11
---
# Companion Army and Formations

## Role in the game — CONFIRMED

- Companions fight for The Pawn; **The Pawn never fights directly**.
- They **follow and stay near their anchor**, The Pawn.
- Player influence is **indirect**, primarily through movement and the army's location relative to The Pawn.
- Individual troop movement and attacks happen automatically; **no direct attack-command interface is planned** currently.
- Before a run, the player chooses composition within unlocked classes and house-provided capacity. See [[Troop Classes and Loadouts]].

## Observed follow prototype — IMPLEMENTED / PROTOTYPE

- Warrior and Archer source scenes were tested with essentially the same follower script.
- Each troop has an exported `formation_offset: Vector2`, editable on the **scene instance** via the Inspector.
- Troop computes `rotated_offset = formation_offset.rotated(pawn.facing_direction.angle())`.
- Its target is `pawn.global_position + rotated_offset`.
- It moves toward the target using `global_position.direction_to(target_position)` until within `STOP_DISTANCE`.
- Reported test constants: `SPEED = 150`; `STOP_DISTANCE = 5.0`. These are **prototype settings, not final stats**.
- Moving troop plays `run` and flips sprite to face travel direction; stopped troop plays `idle`.
- Units were set up to **ignore collisions with fellow allies and The Pawn** while still colliding with enemies/world. See [[Physics Groups and Navigation]].

## Confirmed technical limitation

Direct steering toward an offset can send followers into world obstacles. On the testing island, offsets or the direct path can lie beyond the shoreline; units get stuck trying to reach inaccessible targets.

**Agreed next technical direction:** use `NavigationAgent2D` for route planning, while formation logic remains responsible for *where the soldier wants to be*. This is a **plan, not yet implemented**. Avoid treating a raycast band-aid as the settled solution. See [[Physics Groups and Navigation]].

## Future behavior / not yet specified

- Auto-target selection, aggro ranges, attack timing, attack animation and navigation recovery are **OPEN**.
- Formation slot calculation may become procedural later, but current offsets are per instance; do not pretend a dynamic formation generator exists.
- “Limited distance from The Pawn” is a **design constraint**; no finalized max radius, leash, teleport, or fallback enforcement exists. The prototype currently aims for rotated offsets but does **not** enforce a general maximum-distance rule.
- Formation and navigation are independent: **formation picks the destination; navigation picks a path**.

## Invariants worth keeping

1. Player moves The Pawn, not every ally individually.
2. Allies should not scatter indefinitely away from the Pawn (specific numerical rule TBD).
3. The Pawn's emergency movement should sometimes reposition the army as a trade-off.
4. Keep unit roles meaningful without adding complex manual combat commands.
