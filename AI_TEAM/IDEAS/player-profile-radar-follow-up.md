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

The owner requested a profile statistic showing how many material points a player loses on average. The following calculation decisions are confirmed:

- **Denominator:** calculate average material loss per **100 own moves**.
- **Direct recaptures:** material regained as part of the same immediate exchange/sequence is included when calculating that sequence's net material loss. The temporal upper bound is **two of the player's own half-moves**. Stockfish must additionally assess whether the recapture is causally connected to the original material loss.
- **Unrelated later blunders:** a later, independent opponent blunder must not retroactively offset an earlier material loss.
- **Material values:** pawn = **1**, knight = **3**, bishop = **3**, rook = **5**, queen = **9**; the king has no fixed material value.
- **Promotion:** after a pawn promotes, count the value of the resulting piece (for example, a promoted queen counts as 9).
- **Connected multi-capture sequences:** multiple material losses and gains belonging to one connected exchange/tactical sequence are evaluated as **one combined event**, using the net material change of the complete sequence rather than treating each capture independently.
- **Material-value example:** a rook is worth 5 material points and a knight 3; exchanging a rook for a knight therefore represents a net material loss of **2 points**, not 5.

The exact event-attribution algorithm remains open, including how to identify causally connected sequences and how to attribute net material change when a sequence contains several captures.

## Visualization

- **Playing style:** displayed as a **radar chart (Netzdiagramm)** across the five confirmed dimensions.
- **Average material loss:** displayed as a **heatmap**. This is separate from the playing-style radar chart.

The exact heatmap axes, time/position buckets, aggregation granularity, and color scale remain open.

## Remaining open questions

- Exact event-attribution algorithm for deciding whether a recapture is causally connected to the original material loss.
- Attribution of net material change in connected sequences containing multiple captures.
- Exact heatmap axes, buckets, aggregation granularity, and color scale.
- Exact calculation, scoring, normalization, and aggregation methods for all five playing-style radar dimensions.

## Related documentation

- Main feature dossier: `AI_TEAM/IDEAS/player-profiles-leaderboards.md`
- Notion: [Player Profiles & Leaderboards](https://app.notion.com/p/446933524b29818ba6a8d3745f18a0b5)
