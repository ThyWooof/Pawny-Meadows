---
tags: [pawny-meadows, godot, collisions, navigation]
status: collision-prototype-navigation-planned
updated: 2026-10-11
---
# Physics, Groups and Navigation

## Physics layers and masks — REPORTED PROJECT CONFIGURATION

Godot Project Settings' physics 2D layer labels:

| Layer | Label | Intended participants |
| --- | --- | --- |
| **1** | Pawn / Player | Player character |
| **2** | Allies | Troops |
| **3** | Enemies | Hostile characters |
| **4** | World | Coastline and map obstacles |

The masks discussed and reportedly configured:

| Body | Own layer | Mask (layers it collides with) | Design intention |
| --- | --- | --- | --- |
| Pawn | 1 | **3, 4** | Collide with enemies and world; pass through allies. |
| Allies | 2 | **3, 4** | Collide with enemies and world; pass through Pawn/other allies. |
| Enemies | 3 | **1, 2, 3, 4** | Collide with Pawn, allies, enemies, and world. |
| World | 4 | Geometry setup depends on map node | Provides solid boundaries/obstacles. |

**Important:** these are historical reported values; verify Inspector and project settings. The world layer's *mask* has not been separately specified.

## Scene groups — REPORTED

- `pawn` → root of Pawn scene.
- `allies` → root of friendly troop scenes.
- `enemies` → root of hostile scene(s).
- Applied on source-scene root nodes so every instance enters the intended group.
- Group names are global labels, **not** autoload/singleton scripts.

Prototype dependency: ally script uses `@onready var pawn: CharacterBody2D = get_tree().get_first_node_in_group("pawn")` to find the anchor.

## Collision boundary — IMPLEMENTED / PROTOTYPE

A `StaticBody2D` with a `CollisionPolygon2D` built using **Segments** traces island shore. It should block actors from traversing the water without filling the interior as an obstacle. Source: earlier in-editor testing. See [[Rooms and Test Map]].

## Pathfinding — PLANNED, NOT IMPLEMENTED

Observed issue: followers directly move toward `pawn.global_position + rotated_offset`; shorelines and trees can block routes or put the requested destination outside walkable ground.

Agreed conceptual split:

1. **Formation:** decide the troop's intended position around the Pawn.
2. **NavigationAgent2D:** help find a traversable route toward reachable goals.
3. **Movement:** steer the troop using navigation information and `move_and_slide`.

The exact `NavigationRegion2D`/navigation map generation, obstacle avoidance, agent properties, path-refresh logic, unreachable-offset fallback and collision vs navigation interactions are **not settled or built**.

Raycasts may have future usefulness for line-of-sight, but “add a raycast to ignore coastline” was **not** selected as the main pathfinding solution.

## Tests to run before calling navigation solved

- Pawn stands by shore; formation slot is across/outside water.
- Pawn circles a tree; troop must arrive without oscillating.
- Army re-forms when Pawn changes direction.
- Several troops and enemies coexist without traffic jams.
- Fast Pawn retreats do not break the limited-range escort fantasy.

See [[Companion Army and Formations]], [[Risks and Development Priorities]].
