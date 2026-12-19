---
tags: [pawny-meadows, godot, gdscript, historical]
status: historical-code-from-chat
updated: 2026-10-11
---
# GDScript Snapshots (Historical)

> **IMPORTANT:** These snippets came from earlier project discussions and **are NOT automatically synchronized with the current repository**. They are recorded for understanding how the prototype was built, not as instructions to overwrite existing files. Re-check files, node names and APIs in the actual Godot project first.

## The Pawn — reported working movement snapshot

```gdscript
extends CharacterBody2D

@onready var sprite: AnimatedSprite2D = $AnimatedSprite2D
const SPEED = 200
var facing_direction: Vector2 = Vector2.RIGHT

func _physics_process(_delta: float) -> void:
    var direction = Input.get_vector("move_left", "move_right", "move_up", "move_down")
    velocity = direction * SPEED
    move_and_slide()

    if direction == Vector2.ZERO:
        sprite.play("idle")
    else:
        facing_direction = direction
        if direction.x < 0:
            sprite.flip_h = true
        elif direction.x > 0:
            sprite.flip_h = false
        sprite.play("run")
```

### Behavior

- `Input.get_vector` obtains 2D directional input.
- `move_and_slide()` resolves motion/collisions inside `_physics_process`.
- Facing remembers the last non-zero input direction. Troops use it for rotating formation offsets.
- `SPEED = 200` is a **prototype tuning value**, not a gameplay promise.

## Warrior follower — reported working snapshot

```gdscript
extends CharacterBody2D

@onready var pawn: CharacterBody2D = get_tree().get_first_node_in_group("pawn")
@onready var sprite: AnimatedSprite2D = $AnimatedSprite2D
@export var formation_offset: Vector2 = Vector2(50, 0)

const SPEED = 150
const STOP_DISTANCE = 5.0

func _physics_process(_delta: float) -> void:
    var rotated_offset = formation_offset.rotated(pawn.facing_direction.angle())
    var target_position = pawn.global_position + rotated_offset
    var direction = global_position.direction_to(target_position)

    if global_position.distance_to(target_position) > STOP_DISTANCE:
        velocity = direction * SPEED
        if direction.x < 0:
            sprite.flip_h = true
        elif direction.x > 0:
            sprite.flip_h = false
        sprite.play("run")
    else:
        velocity = Vector2.ZERO
        sprite.play("idle")
    move_and_slide()
```

### Behavior and limits

- Retrieves the Pawn through group `pawn`.
- `formation_offset` is editable in scene-instance Inspector.
- Rotates the offset based on Pawn's facing, then adds the rotated vector to Pawn's **global position**.
- Stops near that desired point (`STOP_DISTANCE = 5.0`) and plays appropriate animations.
- No pathfinding, combat AI or max-distance recovery appears in this snapshot.
- In the prototype, an **Archer follower was reported to work using a duplicate/adaptation of this script**, but the exact Archer source code was not supplied.

## Potential issues to review, not silently rewrite

- The Pawn lookup could be `null` if no node exists in group `pawn` at initialization; no fallback currently shown.
- Direct `direction_to` does not navigate around obstacles or fix destinations beyond a shoreline.
- Repeated animation `play` calls are existing script behavior, not proof of a tested optimization strategy.
- `SPEED`, offset and stop threshold require playtesting with future combat behaviors.

See [[The Pawn - Player Actions]], [[Companion Army and Formations]] and [[Physics Groups and Navigation]].
