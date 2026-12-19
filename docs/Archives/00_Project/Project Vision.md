---
tags: [pawny-meadows, design, overview]
status: confirmed-design
updated: 2026-10-11
---
# Project Vision

## Identity

- **Project:** *Pawny Meadows*.
- **Genre:** Action roguelite with a companion army and light resource management.
- **Setting:** Cute/chibi fantasy kingdom and surrounding dangerous forest.
- **Target platforms:** PC, mobile, and web — **targets**, not guaranteed shipping platforms; controls and exports require testing.
- **Developer:** Solo student project. Third-party art assets are permitted; the user creates the gameplay design, systems, code, and implementation.
- **Main tools:** Godot 4.7.2 stable, GDScript, Obsidian/Markdown for design notes, Tiny Swords (Pixel Frog) visual assets. LibreSprite has been used; Pixelorama is being evaluated, **not adopted as a confirmed replacement**.

## The central fantasy

Play as **The Pawn**, a humble emissary of King Pawnlon V. Lead an automatic troop escort through dangerous forest expeditions, gather resources, return home to develop Pawniolis, and eventually become the very king you served.

## Core pillars — confirmed direction

1. **A vulnerable leader, not a fighter.** The Pawn moves and survives but does not deal direct damage. [[The Pawn - Player Actions]]
2. **Positioning commands the army indirectly.** Units fight automatically, remaining near their anchor. [[Companion Army and Formations]]
3. **Risk versus reward in forest runs.** Explore, fight, avoid dangerous attacks, collect resources, return and reinvest. [[Core Loop and Runs]]
4. **The village has mechanical purpose.** Castle caps progression; class buildings unlock/level troops; houses expand capacity. [[Town Buildings and Upgrade Rules]]
5. **Progression tells a story.** At a significant town-development milestone, the townsfolk crown The Pawn. Runs continue after the ending. [[Coronation Victory and Endgame]]
6. **Readable and playful presentation.** Tiny Swords sprites, short reactive animations, homemade voice-like foley and expressive gibberish. [[Art Audio and Feedback]]

## What makes it distinct

The Pawn's survival and army placement are linked. A Pawn-hunting enemy can force The Pawn to move, pulling the escort out of its preferred position. A small starting force expands through actual rebuilt houses and troop buildings; the town's visible growth maps to gameplay growth.

## Development philosophy

**Prove the Pawn-and-army combat first.** The current combat MVP excludes full town economy, coronation, and all-class content. Build understandable systems, preserve clean foundations, and avoid rapid feature creep. Distinguish MVP from the later complete game; see [[MVP Scope and Milestones]].

## Not yet established

Exact room generation, run exits, item effects, troop balancing, release platforms, final capstone boss implementation, maximum army size, exact coronation trigger, and resource loss on death. See [[Open Questions]].
