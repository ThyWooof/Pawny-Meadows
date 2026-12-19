# Pawny Meadows
## One Page Game Design Document

### Title & Concept
In *Pawny Meadows*, you play as The Pawn, a small adventurer sent by the king of a failing town into a dangerous forest to gather the resources needed to help it grow. The king lends you a small part of his army for protection as you fight through hordes of enemies, expand your forces, and slowly transform your struggling home into the kingdom it deserves to become.

### Genre & Platform
**Genre:** Action roguelite with companion-army and light resource-management elements.
**Engine:** Godot 4 / GDScript (this prototype).
**Platforms:** PC, mobile, and web.

### Main Mechanics / Core Loop
The Pawn gathers resources in the forest by cutting trees for wood, mining gold, and hunting sheep for meat. Gathering is purely the Pawn's job — troops only protect and fight. He acts as the anchor of the army, with allied units staying within a limited range of him, making player positioning important during combat. The Pawn cannot directly damage enemies; combat is handled by the army.

An expedition advances room by room: defeating every enemy in a room opens the way deeper, where greater dangers are matched by more valuable resources. Pawn health, troop health, fallen troops and gathered loot all carry over between rooms. Defeated troops do not die — they flee the expedition, and if the Pawn falls or loses his whole army, he flees too, losing a share of the loot that grows the deeper the expedition went (around 25% early, up to around 75% deep in).

Every five rooms, the expedition reaches a checkpoint camp: a safe place to spend resources recruiting replacements, then choose — return to Pawniolis and bank the loot, or lock in for the next five rooms with no chickening out.

A separate **King's Quota** mode offers endless enemy spawns until a set quota of wood, gold and meat is gathered.

### Classes & Formation
Before a run, the player picks the army's composition, filling the available army slots. Each class holds a default formation line relative to the Pawn, rotating with his facing:

- **Knight** — front line, the defensive wall of the army.
- **Lancer** — second line, longer-reach thrusts poking through the front.
- **Monk** — third line, a pacifist who does not attack at all; healing and support only.
- **Archer** — all the way at the back, ranged damage from safety.

Knight and Archer are available from the start; Lancer and Monk are unlocked by restoring their buildings in town. Checkpoint recruiting can never exceed the unlocked army slots — to hire at camp, someone must have been lost first.

### Objective & Progression
The player's main objective is to help Pawniolis grow, expedition by expedition. Between runs, the player returns to town and invests banked resources across three separate axes:

- **The Castle** sets the town's stage, the building-improvement limit, and the ceiling on army size.
- **Houses** unlock the actual army slots, starting at 3 and growing to 11, never above the Castle's ceiling.
- **Barracks** unlock and upgrade each troop class individually.

The town itself progresses through themed stages — Ruined, then Blue, Red, Purple and Gold, with buildings and troops recoloring as Pawniolis recovers. There is no mandatory final boss: at **Town Stage 4 (Gold)**, the people realise the Pawn, not the king, saved them, cast King Pawnlon V aside, and crown The Pawn. A further **Stage 5 (Black)** is optional postgame legacy content, with a possible secret boss.

### Narrative & Setting
The struggling "Kingdom" of **Pawniolis** is, for lack of a better word, not much of a kingdom at all. Its ruler, **King Pawnlon V**, sends his most trusted — and expendable — subject into the surrounding forest to gather the resources needed for the town to grow.

Entrusted with a small group of soldiers, The Pawn must face dangerous forest beasts and critters while helping Pawniolis become the kingdom it so desperately wants to be — until the town decides he deserves the crown more than the king does.

### Visual & Audio Style
*Pawny Meadows* uses the **Tiny Swords** asset pack as its visual foundation, giving the game a cute, chubby and chibi-inspired fantasy style with bright colors and playful proportions. The licensed asset files themselves are not included in this repository.

Its sound design follows the same playful direction, using simple voice-made effects such as "swoosh", "rah" and subtle spoken footsteps. Characters communicate through short, expressive gibberish inspired by *Animal Crossing*, giving units personality without requiring full voice acting.

### Scope & Risks
*Pawny Meadows* aims to deliver a complete roguelite experience without exceeding the limits of a solo student project. The intended scope includes the Pawn, the companion-army system, resource gathering, randomized forest rooms with checkpoint camps, enemy encounters, town progression through to the coronation, and optional postgame content.

The main risks are the complexity of companion AI, balancing the army around the Pawn, keeping randomized encounters interesting, and preventing the progression systems from expanding beyond the available development time.

These risks will be controlled by keeping troop behavior simple, limiting the number of systems required for the first complete version, and prioritizing a small but fully playable experience over additional content.

### Current Prototype Status
The Godot prototype in this repository has Pawn movement and animation, Knight and Archer companions with formation-following behaviour, enemy prototype behaviour, and a testing island environment with animated water and collision. Combat depth, resource gathering, multi-room expeditions, checkpoint camps, town progression, army selection and the coronation ending are design targets, not finished features yet.
