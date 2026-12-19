---
tags: [pawny-meadows, combat, enemies]
status: confirmed-design-not-yet-fully-implemented
updated: 2026-10-11
---
# Combat, Enemies and Telegraphs

## Central combat rule — CONFIRMED DESIGN

**The Pawn never deals direct attack damage.** Automatic troops conduct combat; the player repositions The Pawn to guide and preserve the army while keeping the Pawn safe.

## Enemy behavior categories — CONFIRMED DIRECTION

| Enemy category | Targeting concept | Why it exists |
| --- | --- | --- |
| Regular forest enemies | Primarily fight the allied army | Give units their frontline role and make composition matter. |
| **Pawn-hunting enemies** | Ignore troops and pursue The Pawn directly | Prevent indefinite safety behind soldiers; create survival pressure. |

These are **gameplay categories**, not finalized enemy species/classes. Exact AI priority when targets move or disappear is undecided.

## Warning zones and avoidance — CONFIRMED

- Some enemy attacks visually mark dangerous areas, e.g. **red zones on the ground**.
- The player has a short window to **walk outside the indicated area** before damage occurs.
- There is **no dedicated dodge/dash/roll button**; ordinary movement is the intended avoidance mechanic.
- Design implication: warning times/zone sizes must be tuned so movement-only dodging is reasonably readable and possible. Timing, shapes, speed, damage and invulnerability details are **not finalized**.

## Encounter pressure

A Pawn-hunting threat forces the player to leave an advantageous position, and soldiers must respond to the moving anchor. This creates the central trade-off between personal survival and positioning troops well.

## Prototype status (at documentation time)

- Basic Pawn and follower movement: **working prototypes**.
- Enemy seeking / attacking / damage: **planned next work**, not confirmed working.
- Warrior attacking and Archer shooting: **planned next work**, not confirmed working.
- Health, damage/death, warning-zone attacks and combat HUD: **planned**, not confirmed complete.

## Open design points

- Enemy melee/ranged roster; initial test enemy behavior.
- How troops acquire, prioritize and switch targets; whether enemies can block one another.
- Troop health/deaths, Pawn HP and restart consequences.
- Whether red warning zones belong to all/some enemies and how readable they remain with many allies.
- Hitboxes, attack telegraphs, cooldowns, boss mechanics and difficulty progression.

See [[MVP Scope and Milestones]], [[Physics Groups and Navigation]], [[Open Questions]].
