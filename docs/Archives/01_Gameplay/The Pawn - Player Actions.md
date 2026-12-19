---
tags: [pawny-meadows, gameplay, pawn]
status: confirmed-design-and-prototype-movement
updated: 2026-10-11
---
# The Pawn — Player Actions

## Confirmed gameplay contract

- The Pawn is **directly controlled by the player**.
- The Pawn **cannot attack or deal direct damage**. The army handles combat.
- The Pawn is the **anchor** that companion positioning follows.
- During fights, the player primarily **moves to survive** and to indirectly influence where soldiers fight.
- Some enemies explicitly target The Pawn, even past the army.
- Some hostile attacks mark danger zones (such as red ground patches). Avoid them by **walking clear before the attack**.
- **No dedicated dodge button, dash, dodge roll, or special invulnerability move** in the current design.
- The Pawn gathers/collects wood, gold, meat, and items on runs; exact interactions not yet implemented/defined.

## Reported movement prototype — IMPLEMENTED / PROTOTYPE

- Pawn root: `CharacterBody2D`; sprite child: `AnimatedSprite2D`.
- Input via `Input.get_vector("move_left", "move_right", "move_up", "move_down")`.
- Motion uses `velocity = direction * SPEED` and `move_and_slide()` in `_physics_process`.
- Reported `SPEED = 200` (prototype value, **not a locked balancing number**).
- Play `idle` when no input and `run` while moving; `flip_h` for horizontal orientation.
- `facing_direction` retains the last non-zero movement direction, starting from `Vector2.RIGHT`; the army uses its angle to rotate formation offsets.
- See [[GDScript Snapshots]] for the historical script.

## Prototype vs final behavior

The Pawn currently serves as a movement/formation anchor. **Pawn health, death, damage interactions, attack telegraph avoidance, tree-chopping/mining/sheep gathering and item pickups are planned, not confirmed implemented.**

## Design tension to resolve

The GDD says The Pawn “hunts sheep” while also forbidding direct damage. How that harvesting interaction works is **OPEN** (e.g., troops vs interaction), and must not be invented in code/docs without deciding. See [[Resources and Items]].

## Design principle

The player should have something meaningful to do during attacks even though they do not swing a weapon: evade threats, lead allies, and make decisions about when/where to gather. See [[Combat Enemies and Telegraphs]].
