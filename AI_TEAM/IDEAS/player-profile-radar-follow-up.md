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

The owner requested a profile statistic showing how many material points a player loses on average. The following calculation decisions are now confirmed:

- **Denominator:** calculate average material loss per **100 own moves**.
- **Direct recaptures:** material regained as part of the same immediate exchange/sequence is included when calculating that sequence's net material loss. The temporal upper bound is **two of the player's own half-moves**. Stockfish must additionally assess whether the recapture is causally connected to the original material loss.
- **Unrelated later blunders:** a later, independent opponent blunder must not retroactively offset an earlier material loss.
- **Owner clarification of material values:** a rook is worth 5 material points and a knight 3; exchanging a rook for a knight therefore represents a net material loss of **2 points**, not 5. The statistic must account for the difference in material values, not simply count the full value of the lost piece.

The exact event-attribution algorithm and complete piece-value table remain open. The immediate-recapture rule must distinguish a connected exchange sequence from an unrelated later material gain.

## Remaining open questions

- Exact event-attribution algorithm for deciding whether a recapture is causally connected to the original material loss.
- Complete piece-value table and treatment of special cases such as promotions or exchange sequences with multiple captures.
- Exact calculation, scoring, normalization, and aggregation methods for all five playing-style radar dimensions.

## Related documentation

- Main feature dossier: `AI_TEAM/IDEAS/player-profiles-leaderboards.md`
- Notion: [Player Profiles & Leaderboards](https://app.notion.com/p/446933524b29818ba6a8d3745f18a0b5)
