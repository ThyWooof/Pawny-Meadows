---
tags: [pawny-meadows, godot, technical]
status: historical-prototype-snapshot
updated: 2026-10-11
---
# Godot Project and Scenes

> **Verification caution:** Based on project conversations, not an inspection of the live repo. Compare with current Godot scene tree before modifying or citing exact paths.

## Toolchain — REPORTED

| Tool | Role |
| --- | --- |
| **Godot 4.7.2 stable** | Main engine (version reported in project conversations). |
| **GDScript** | Gameplay scripting. |
| **Compatibility renderer** | Prototype rendering mode. |
| **Tiny Swords / Pixel Frog** | Imported pixel-art visual base. |
| **Obsidian / Markdown** | Notes and design archive. |
| **LibreSprite** | Pixel-art editing; Pixelorama under evaluation only. |
| **GitHub** | New teacher-visible repository for Mari to review GDD and progress. |

## Naming and organization — REPORTED

- File/script convention: `snake_case`.
- Godot nodes: `PascalCase` (e.g., `AnimatedSprite2D`, `LevelLayers`, `TestingHub`).
- Global groups named `pawn`, `allies`, `enemies` set on **root `CharacterBody2D` nodes of the relevant character source scenes**, so instances inherit them.
- `get_tree().get_first_node_in_group("pawn")` can locate the scene's Pawn without hardcoding a path.

## Testing island scene — REPORTED

```text
TestingHub (Node2D)  [testing_hub.tscn]
├── LevelLayers
│   ├── Trees
│   ├── Details
│   ├── Ground
│   ├── Water
│   └── Background
└── Entities
    ├── Pawn
    ├── Troops
    │   ├── Warrior (scene instance)
    │   └── Archer (scene instance)
    └── Enemies
```

This is a conceptual hierarchy from chat: grouping/instance names might differ in the actual file.

## Character conventions — REPORTED

- The Pawn and troop roots are `CharacterBody2D`.
- `AnimatedSprite2D` children provide animation.
- Input actions use `move_left`, `move_right`, `move_up`, `move_down`.
- Velocity and `move_and_slide` are used for character movement.
- Formation offsets are exported on individual troop scene instances.
- Coastline uses `StaticBody2D` with segment-built `CollisionPolygon2D`.

## Project facts vs plans

**Already prototyped:** moving/animated Pawn, basic follow-to-formation Warrior and Archer, test island/coastline boundary, physics layer/group setup.

**Not confirmed built:** AI navigation, enemy combat AI, archer projectiles, soldier attack, health/death, resource interactions, rooms, HUD, town upgrading, coronation.

See [[Physics Groups and Navigation]] and [[GDScript Snapshots]].
