# Chesslytics — Player Profile Radar Follow-up

**Status:** Owner-confirmed decisions and requested metric, recorded 2026-12-31. This document supplements and supersedes any earlier statement in `player-profiles-leaderboards.md` that the operational definitions of all radar dimensions remain open. It does not finalize calculation formulas.

## Confirmed playing-style radar definitions

The radar chart retains five dimensions: Aggressiveness, Defensive Behavior, Tactical Activity, Positional Play, and Initiative & Activity. Risk Appetite remains removed. The previously confirmed 0–100 scale and neutral descriptive interpretation remain unchanged.

- **Aggressiveness:** combines direct king attacks and concrete threats with general initiative, forcing play, and sustained pressure.
- **Defensive Behavior:** combines early recognition of opponent threats and avoidance of tactical errors with active, effective defense in difficult positions.
- **Tactical Activity:** combines creating and using one's own tactical opportunities with recognizing and exploiting tactical chances already available in the position.
- **Positional Play:** measures how well a player handles piece activity, pawn structure, space control, and king safety.
- **Initiative & Activity:** combines taking the initiative and forcing the opponent to respond with actively developing, coordinating, and improving one's own pieces.

Exact calculation methods, scoring rules, normalization, and aggregation across games remain open for all five dimensions.

## Additional requested profile statistic: average material loss

The owner requested a profile statistic showing how many material points a player loses on average. This is a confirmed feature request, but the precise definition and calculation are not yet decided.

The specification must clarify at least:
- whether the denominator is games, own moves, or another unit;
- how to distinguish material losses attributable to the player's decisions from ordinary exchanges;
- how to treat material later regained through recaptures or other sequences;
- whether the statistic measures gross material lost, net material balance change, or engine-attributed avoidable material loss.

Do not treat any of these candidate interpretations as an owner decision until explicitly confirmed.

## Next open question

How should average material loss be defined and calculated: per game, per own move, or another denominator, and how should ordinary exchanges and later recaptures be treated?

## Related documentation

- Main feature dossier: `AI_TEAM/IDEAS/player-profiles-leaderboards.md`
- Notion: [Player Profiles & Leaderboards](https://app.notion.com/p/446933524b29818ba6a8d3745f18a0b5)
