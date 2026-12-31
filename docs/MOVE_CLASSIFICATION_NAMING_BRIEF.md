# Chesslytics Move Classification — Naming Brief

Status: Six names owner-confirmed; category mapping, definitions, scoring boundaries, and visual design remain open.
Date: 2026-12-31

## Confirmed product decisions

- Use six distinct move classifications.
- All six categories receive original Chesslytics brand names; do not simply rename or reproduce another chess platform's taxonomy.
- Names are in English.
- Naming style is modern and distinctive, with subtle chess-related identity.
- Use a hybrid of creativity and intuitive meaning: names should be memorable while giving users a reasonable first impression of move quality. Short descriptions/tooltips may explain precise meanings.
- Design an independently developed Chesslytics taxonomy and visual language. Do not copy Chess.com's category set, distinctive visual identity, color/icon mapping, or category presentation.

## Accepted names (5 of 6)

The owner likes and accepts the following five names:

- **Foresight**
- **Masterful**
- **Precise**
- **Solid**
- **Dubious**

The previously suggested name **Costly** is explicitly rejected and must not be used. The sixth name remains open. The final category-to-name mapping, ordering, and exact definitions have not yet been approved.

## Additional marker: Book Move

**Book Move** is accepted as an additional move marker, not as one of the six quality classifications.

A move receives the Book Move marker only when:
- It appears in the configured opening database for the exact position reached by the concrete preceding move sequence.
- The played move is recorded as a database continuation for that exact position.

Do not award Book Move merely because the move is generally known in opening theory or appears somewhere in the database in a different position/sequence. The database match is authoritative. The exact database/provider, coverage, update policy, and handling of transpositions are not yet specified; the confirmed rule requires matching the concrete position and move sequence.

## Still open

- The sixth classification name.
- Exact meaning and criteria for each of the six classifications.
- Category-to-name mapping and ordering.
- Score boundaries and thresholds.
- Colors, symbols, and visual treatment.
- Opening database/provider, coverage, update policy, and technical matching details.

## Guardrail

This brief records owner-confirmed naming preferences and the Book Move recognition rule. It does not approve final classification thresholds, scoring logic, or UI implementation. Keep the final names, definitions, and visual system original and internally consistent.


## Sixth accepted name: Disastrous

The owner selected **Disastrous** as the sixth name. The complete six-name set is:
- **Foresight**
- **Masterful**
- **Precise**
- **Solid**
- **Dubious**
- **Disastrous**

The owner confirmed that Disastrous may apply both to exceptionally severe objective move errors and to moves that substantially destroy a previously winning position. In the latter case, it may apply when the winning advantage is significantly reduced even if the player remains better, and also when the position becomes approximately equal. It is not restricted to a win-to-loss reversal.

Assess this concept using a combination of:
- Expected-Points (EP) loss.
- Change in win probability, conditioned on the player's Elo strength.

The exact quantitative threshold, operational calibration, and category mapping remain open. This is not yet a validated scoring rule or implementation contract.
