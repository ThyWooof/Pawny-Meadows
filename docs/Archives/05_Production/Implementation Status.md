---
tags: [pawny-meadows, production, implementation]
updated: 2026-10-11
---
# Implementation Status

> Status reflects **what the user reported doing/testing by 11 October 2026**. No complete Godot repository was supplied for verification. **Don't mark a feature complete just because it's described in the GDD.**

| Feature | Status | Evidence / distinction |
| --- | --- | --- |
| Pawn 2D movement | **IMPLEMENTED / PROTOTYPE** | Input vector, CharacterBody2D, `move_and_slide`. |
| Pawn idle/run and facing | **IMPLEMENTED / PROTOTYPE** | AnimatedSprite2D, `flip_h`, persistent `facing_direction`. |
| Basic Warrior follow | **IMPLEMENTED / PROTOTYPE** | Offset-rotated direct-follow script. |
| Basic Archer follow | **IMPLEMENTED / PROTOTYPE** | Reported duplication/adaptation of follower script. No shooting yet. |
| Formation slots | **IMPLEMENTED / PROTOTYPE** | Exported per-instance offsets. Dynamic formation system not present. |
| Group and layer setup | **IMPLEMENTED / PROTOTYPE** | Named physics layers and node groups reportedly configured. |
| Grassy testing island, animated water | **IMPLEMENTED / PROTOTYPE** | `testing_hub.tscn` layout, decorations. |
| Island/water collision | **IMPLEMENTED / PROTOTYPE** | Segments `CollisionPolygon2D` on `StaticBody2D`. |
| Ally pathfinding around obstacles | **PLANNED** | NavigationAgent2D next; direct follower currently gets stuck. |
| Trees with collision / Y-sorting | **TO DO** | Map polish planned. |
| Enemy targeting and attacks | **TO DO** | Enemy scene/category intentions only. |
| Warrior melee attack | **TO DO** | Concept, no working combat reported. |
| Archer ranged attack | **TO DO** | Concept, no working ranged system reported. |
| Pawn health/death | **TO DO** | Part of combat MVP scope. |
| Pawn hunters, red telegraphs | **CONFIRMED DESIGN / NOT IMPLEMENTED** | Detailed in combat GDD. |
| Resources and item collection | **CONFIRMED DESIGN / NOT IMPLEMENTED** | Types known; interactions/economy undecided. |
| Multi-room runs and random spawns | **PLANNED** | Target ~five-room test. |
| HUD with health and troop count | **PLANNED** | MVP should-have priority in latest README. |
| Building restores/upgrades | **CONFIRMED DESIGN / NOT IMPLEMENTED** | Castle, class buildings, houses. |
| Army-loadout selection UI | **CONFIRMED DESIGN / NOT IMPLEMENTED** | Free composition at preparation phase. |
| Coronation, crown, endgame | **CONFIRMED DESIGN / NOT IMPLEMENTED** | Story progression milestone, no code. |
| Tweens for interactions/hits | **PLANNED VISUAL RULE** | Brief experiments; do not assume every reaction exists. |

## Next verification when returning to Godot

1. Inspect scene hierarchy for `TestingHub`, Pawn, Warrior, Archer and Enemy.
2. Confirm actual scripts still match [[GDScript Snapshots]].
3. Confirm Inspector layer/mask and root group settings.
4. Test formation bug by the coastline.
5. Only then update this table with dates and new evidence.

Use [[Changelog and Review Process]] when changing completion states.
