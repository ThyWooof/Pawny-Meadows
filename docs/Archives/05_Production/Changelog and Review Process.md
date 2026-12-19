---
tags: [pawny-meadows, changelog, documentation]
updated: 2026-10-11
---
# Changelog and Review Process

## 2026-10-11 — Initial documentation snapshot

Created this multi-file Obsidian-ready system archive by consolidating:

- The original One Page GDD and its proposed first-playable focus.
- Mari's GitHub review about the objective, player actions, progression and flowchart.
- The revised GitHub GDD with the **town-driven coronation**, survival-by-movement combat, **castle + troop buildings + houses** progression and pre-run army selection.
- Historical Godot discussions: Pawn movement, rotating formation followers, testing island/coastline collision, group/layer setup and navigation plans.
- Earlier art/audio and workflow decisions.

**Not claimed:** that the assistant opened the latest GitHub repository or Godot source files; that unimplemented systems are complete; or that provisional numbers are final.

## Change-log template (copy when returning)

```md
### YYYY-MM-DD — Short change title
- **Decision ID / note:** D-000 — [[Decision Register]]
- **Was:** ...
- **Now:** ...
- **Why:** playtest, teacher feedback, scope or technical limitation.
- **Implementation evidence:** scene/script/commit, or "design-only".
- **Open follow-up:** ...
```

## Review checklist after a play session

- Did an existing **decision** change? Update register and linked note.
- Was a feature actually **implemented and tested**? Update [[Implementation Status]].
- Was an issue merely **proposed**? Add to [[Open Questions]], not to the confirmed systems.
- Did a prototype value change (`SPEED`, `STOP_DISTANCE`, offset)? Update code snapshot **only after checking the actual source**, and date it.
- Did the GitHub One Page GDD change? Archive another dated snapshot and flag which design record it supersedes.

## Source precedence (not automatic truth)

1. **Explicit latest user decision** has priority over earlier brainstorming for game design.
2. **Current checked Godot project files** establish implementation truth once reviewed.
3. **Latest GDD** describes planned public-facing design; its statements are not implementation evidence.
4. **Earlier GDD and teacher examples** are historical context, not instructions that supersede newer decisions.

## Invariants worth re-checking before accepting new features

- Does The Pawn still avoid combat rather than attack?
- Does moving the Pawn remain the primary indirect army control?
- Does the new feature preserve building-based progression rather than bypassing it?
- Does an added mechanic change the first combat MVP's narrow scope?
- Is a numeric value/feature actually confirmed or still just a testing idea?
