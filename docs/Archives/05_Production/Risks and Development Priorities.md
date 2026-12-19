---
tags: [pawny-meadows, production, risk]
status: working-priorities
updated: 2026-10-11
---
# Risks and Development Priorities

## Primary risks explicitly discussed

| Risk | Why it matters | Response already agreed or planned |
| --- | --- | --- |
| Ally movement/navigation | Direct formation-follow gets stuck against island boundaries and obstacles. | Separate formation target from NavigationAgent2D route planning; validate in test island. |
| Army vs Pawn control balance | If troops play the game automatically, Pawn may be too passive; if Pawn hunters are unfair, game feels helpless. | Indirect positioning plus clear danger zones and some Pawn-hunting enemies; balance through playtests. |
| Attack readability | Little Pawn must escape warnings without a dash. | Test red danger shapes, timers and normal walking speed. |
| Encounter repetition | Random encounters can feel monotonous without enough variety. | Start with small combat sample, add variance only when loop works. |
| Town/resource economy scope | Several buildings and currencies can balloon beyond solo-project capacity. | First prove core combat; then layer systems, leave costs/caps TBD. |
| Technical/performance scaling | More autonomous troops/enemies complicate targeting and navigation. | Avoid promising a maximum unit count before testing. |
| Student workload / burnout | The user is learning Godot while developing alone. | Small, learnable milestones, time to rest, teacher review, no arbitrary two-week MVP promise. |

## Near-term technical focus

- Current blocker: followers route badly when desired formation points are across barriers or water.
- Next: navigation proof, simple enemy combat, Warrior + Archer attack prototypes, basic survival loop.
- Then: test encounter readability, minimal HUD and a compact room sequence.
- Tree collisions, Y-sort, basic SFX/foley and reactive Tweens are worthwhile polish once movement/combat hold up.

## Avoid scope creep by recording suggestions

A useful idea becomes **OPEN** or **DEFERRED** until explicitly approved and scheduled. A sprite in the asset pack is **not** a commitment to add a matching feature. A teacher's diagram illustrates communication, not necessarily a final mechanic.

## Collaboration and workflow

- **Mari** (Game Design teacher, he/him) has offered direct review through a GitHub repository and GDD comments.
- **Mário** is the Project teacher.
- Game documentation (One Page GDD, core flowchart, MoSCoW) can be reviewed before committing major coding changes.
- User values understanding and writing their own code over pasting generated systems wholesale. Notes should explain *why* decisions were made.

See [[MVP Scope and Milestones]], [[Decision Register]] and [[Changelog and Review Process]].
