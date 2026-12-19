---
tags: [pawny-meadows, decisions, canon]
updated: 2026-10-11
---
# Decision Register

> **Use this page when a future discussion starts drifting.** “Confirmed” means approved *design*, not necessarily implemented. Changes require explicit reconsideration, not accidental reinterpretation. IDs are stable references, not implementation task numbers.

| ID | Decision / constraint | State | Detail |
| --- | --- | --- | --- |
| D-001 | The Pawn is player-controlled, moves, and **cannot attack or deal direct damage**. | CONFIRMED | [[The Pawn - Player Actions]] |
| D-002 | Troops follow The Pawn and fight **autonomously**; the Pawn anchors their positions. | CONFIRMED | [[Companion Army and Formations]] |
| D-003 | No direct per-soldier attack commands in the **current** design. | CONFIRMED | [[Companion Army and Formations]] |
| D-004 | Certain enemies specifically seek The Pawn and ignore the escort. | CONFIRMED | [[Combat Enemies and Telegraphs]] |
| D-005 | Some attacks show ground danger areas; players **walk** out. No separate dash, roll, or dodge move. | CONFIRMED | [[Combat Enemies and Telegraphs]] |
| D-006 | Wood from trees, gold from mines, meat from sheep, and collectible items in forest runs. | CONFIRMED DIRECTION | Gathering method/details TBD. [[Resources and Items]] |
| D-007 | Between runs, use gathered resources to rebuild and upgrade Pawniolis. | CONFIRMED | [[Town Buildings and Upgrade Rules]] |
| D-008 | Castle level limits levels attainable by other buildings (e.g. Level 2 gate). | CONFIRMED | [[Town Buildings and Upgrade Rules]] |
| D-009 | Every troop class has its own building; restore to unlock, upgrade to level that class. | CONFIRMED | [[Town Buildings and Upgrade Rules]] |
| D-010 | Houses determine capacity for starting troops; building/upgrading houses grows the force. | CONFIRMED | Exact numbers TBD. [[Town Buildings and Upgrade Rules]] |
| D-011 | Begin with a **small escort, approximately 2–3 Knights**, not five. | PROVISIONAL COUNT | [[Troop Classes and Loadouts]] |
| D-012 | Freely choose unlocked troop-class composition before a run within army capacity. | CONFIRMED | [[Troop Classes and Loadouts]] |
| D-013 | **No extra troop recruitment inside runs** in the initial version. | DEFERRED FEATURE | May be reconsidered later. [[Troop Classes and Loadouts]] |
| D-014 | Coronation is caused by **town development**, not final-boss defeat. | CONFIRMED | Threshold ~50–75% is provisional. [[Coronation Victory and Endgame]] |
| D-015 | Townsfolk replace Pawnlon V with The Pawn; The Pawn gains a visible little crown. | CONFIRMED | [[Narrative and World]] |
| D-016 | Continue runs after coronation; full progression = maximize town and unlock planned content; runs remain replayable. | CONFIRMED | [[Coronation Victory and Endgame]] |
| D-017 | Intended full game includes randomized forest encounters/rooms and deeper dangerous areas. | PLANNED | Room-count/exit specifics TBD. [[Rooms and Test Map]] |
| D-018 | First playable milestone is a **combat prototype** before building the town meta-game. | CONFIRMED SCOPE | [[MVP Scope and Milestones]] |
| D-019 | Use short reactive Tweens for world feedback, **not continuous idle bobbing**. | CONFIRMED ART DIRECTION | [[Art Audio and Feedback]] |
| D-020 | Main engine Godot with GDScript; scene groups for Pawn/allies/enemies. | IMPLEMENTED BASIS | [[Godot Project and Scenes]] |
| D-021 | Army slots increase as Pawniolis is built; **maximum capacity is not finalized**. | CONFIRMED/OPEN LIMIT | A possible ~10 is **only an idea**. [[Troop Classes and Loadouts]] |
| D-022 | A final forest boss may act as a later capstone, but does not trigger the coronation. | OPEN SCOPE | [[Coronation Victory and Endgame]] |
| D-023 | The tiny army fantasy includes melee front-liners, ranged Archers, Lancers and healing Monks. | PLANNED ROLES | Exact final class roster/balance TBD. [[Troop Classes and Loadouts]] |

## Critical boundaries

- **Do not silently restore “five starting units”** from the old One Page GDD. Replaced by a small ~2–3 Knight start and growing house capacity (D-011/D-010).
- **Do not make killing the final boss the ending.** Town development produces the coronation (D-014).
- **Do not add active attacks, direct army commands, dodge rolls or dashes** without a fresh design decision (D-001/D-003/D-005).
- **Do not promise mid-run recruitment** as part of the initial release (D-013).
- **Do not present planned combat or town systems as coded.** Check [[Implementation Status]].

## Source history

Most D-001–D-018 and D-021–D-022 reflect explicit October 11 discussion incorporated into [[GitHub GDD Snapshot - 2026-10-11]]. D-019/D-020/D-023 and technical details were established in earlier Pawny Meadows project discussions. No separate source-code repository was supplied for this documentation pass.
