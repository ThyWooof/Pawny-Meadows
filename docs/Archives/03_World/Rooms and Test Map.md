---
tags: [pawny-meadows, levels, world, prototype]
status: prototype-plus-planned-generation
updated: 2026-10-11
---
# Rooms and Test Map

## Intended forest structure — PLANNED

- The full game features **forest rooms/areas**, encounters with enemies and resources, and deeper zones with greater threats/rewards.
- Some encounter layouts or enemy spawns should be **randomized**.
- The early One Page GDD identified **five looping rooms with randomized enemy spawns** for a playable slice. The October 11 MoSCoW treats a short multi-room sequence (target five) as **Should Have** for the first combat MVP, not a prerequisite to test movement.
- Specific generation algorithm, exits, layouts, room-clear triggers and run termination remain **OPEN**.

## Actual test environment — IMPLEMENTED / PROTOTYPE

Scene referred to as `testing_hub.tscn`, with `TestingHub` as the `Node2D` root:

```text
TestingHub (Node2D)
├── LevelLayers
│   ├── Trees
│   ├── Details
│   ├── Ground
│   ├── Water
│   └── Background
└── Entities
    ├── Pawn
    ├── Troops (Warrior/Archer instances)
    └── Enemies
```

This is a **historical scene-tree outline from discussion**, not verified by opening the latest Godot project. The island is hand-built grass surrounded by animated turquoise water, with decorations such as trees/shrubs.

## Coastline collision — IMPLEMENTED / PROTOTYPE

- Water boundary uses `StaticBody2D` plus `CollisionPolygon2D`.
- Polygon was created using the **Segments** build mode (not the filled **Solids** mode) to block crossing the coastline while leaving the island interior walkable.
- World collision belongs on physics layer 4. This fixed the ability to walk across water (jokingly “Jesus mode”).
- Formations/pathing may still attempt unreachable offsets across water; that is a navigation problem, not necessarily a failure of collision boundaries.

## Known outstanding level tasks

- An appropriately spacious connected combat arena on the testing island.
- Solid collisions on trees/obstacles where needed.
- Y-sorting so characters layer naturally behind/in front of world objects.
- Navigation map/regions/agent setup for allies to path around obstacles.
- Actual room-to-room transitions and randomized encounter spawning.

See [[Physics Groups and Navigation]], [[Godot Project and Scenes]], [[MVP Scope and Milestones]].
