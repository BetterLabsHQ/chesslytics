# Chesslytics Move Classification — Naming Brief

Status: Six names and their strongest-to-weakest order owner-confirmed; preliminary color direction and icon motifs owner-confirmed; exact definitions, numeric scoring boundaries, and production UI details remain open.
Date: 2026-12-31

## Confirmed product decisions

- Use six distinct move classifications.
- All six categories receive original Chesslytics brand names; do not simply rename or reproduce another chess platform's taxonomy.
- Names are in English.
- Naming style is modern and distinctive, with subtle chess-related identity.
- Use a hybrid of creativity and intuitive meaning: names should be memorable while giving users a reasonable first impression of move quality. Short descriptions/tooltips may explain precise meanings.
- Design an independently developed Chesslytics taxonomy and visual language. Do not copy Chess.com's category set, distinctive visual identity, color/icon mapping, or category presentation.

## Accepted names (6 of 6)

The owner accepts all six names:

- **Foresight**
- **Masterful**
- **Precise**
- **Solid**
- **Dubious**
- **Disastrous**

The previously suggested name **Costly** is explicitly rejected and must not be used. The final category-to-score mapping, ordering, exact definitions, and boundaries have not yet been approved.

## Additional marker: Book Move

**Book Move** is accepted as an additional move marker, not as one of the six quality classifications.

A move receives the Book Move marker only when:
- It appears in the configured opening database for the exact position reached by the concrete preceding move sequence.
- The played move is recorded as a database continuation for that exact position.

Do not award Book Move merely because the move is generally known in opening theory or appears somewhere in the database in a different position/sequence. The database match is authoritative. The exact database/provider, coverage, update policy, and handling of transpositions are not yet specified; the confirmed rule requires matching the concrete position and move sequence.

## Still open

- Exact meaning and criteria for each of the six classifications.
- Exact operational definitions and category-to-score mapping; the strongest-to-weakest order is now owner-confirmed.
- Score boundaries and thresholds.
- Exact icon construction and production UI treatment; the owner-confirmed icon motifs are recorded below. The preliminary color direction is recorded below.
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

## Preliminary color direction (owner-confirmed, 2026-12-31)

These values are a preliminary design direction for review, not a production UI implementation contract.

| Classification / marker | HEX | Direction |
| --- | --- | --- |
| Foresight | `#7200FF` | Strong, vivid violet |
| Masterful | `#C45BEB` | Lighter lilac / purple |
| Precise | `#43A879` | Mid green |
| Solid | `#A8C96A` | Lighter yellow-green |
| Dubious | `#FFC371` | Apricot |
| Disastrous | `#FF0000` | Bright signal red |
| Book Move | `#FFFFFF` | White; separate marker, not a seventh quality classification |

The owner requested a tonal progression from Precise through Solid that transitions naturally into the apricot used for Dubious. The green-to-apricot stops are a preliminary visual proposal and may be refined after viewing them in the actual interface. The generated preview is illustrative only; it does not settle exact rendering, contrast, accessibility, theme behavior, gradients, or implementation details.

Still open: final category-to-score mapping and boundaries; accessibility/contrast validation; exact UI rendering and theme behavior; and whether intermediate gradient stops or additional shades are needed.


## Owner-confirmed icon design system (2026-12-31)

### Design direction

- Use a hybrid icon system: one consistent Chesslytics visual foundation with distinct motif shapes for each classification.
- Use minimalist geometry with subtle chess-related details.
- Keep the personality balanced, modern, and premium; avoid playful or aggressively styled icons.
- Use clear outlines with selectively filled elements for emphasis.

### Accepted icon motifs

| Classification / marker | Icon motif | Role |
| --- | --- | --- |
| Foresight | An eye with a subtle chess reference | Move-quality classification |
| Masterful | A crown | Move-quality classification |
| Precise | A target / bullseye | Move-quality classification |
| Solid | A shield | Move-quality classification |
| Dubious | A question mark | Move-quality classification |
| Disastrous | A broken chess piece | Move-quality classification |
| Book Move | An open book | Separate opening-theory marker, not a seventh quality classification |

The motifs are owner-approved concepts, not finished icon artwork. Exact geometry, chess details, stroke widths, proportions, and filled-versus-outline balance remain open.

Use the preliminary owner-confirmed palette above for previews, while treating color and icon presentation as a design draft rather than a production implementation contract.

### Still open

- Exact construction and distinctive details for each icon.
- Dimensions, stroke widths, corner treatment, and optical alignment.
- White Book Move marker contrast on light and dark surfaces.
- Accessibility and contrast validation, including recognition without color.
- Final component treatment in the actual interface.


## Owner-confirmed classification order and missed-alternative weighting (2026-12-31)

The owner confirmed that the six classifications form one continuous ordered scale, from strongest to weakest:

**Foresight → Masterful → Precise → Solid → Dubious → Disastrous**

This confirms the category order, not numeric score boundaries or thresholds.

**Solid** is the neutral midpoint: an ordinary, sound move without a notable special strength or meaningful error. A slight improvement may still fit Solid. The owner has not confirmed that slight inaccuracies should be included in Solid.

When a played move is itself solid/good but overlooks a substantially stronger alternative, assess both the quality of the missed alternative and how difficult it would have been for the player to recognize at their Elo level. For this specific missed-alternative assessment:

- **35%** — objective quality/strength of the missed alternative relative to the played move.
- **65%** — human recognizability: how difficult the stronger alternative would have been to find for the player at the relevant Elo.

This 35/65 weighting applies only to the missed-stronger-alternative assessment. It does not replace the previously confirmed 50/50 weighting between the overall objective evaluation-loss and human move-finding-difficulty dimensions.

Still open: precise operational definitions for each category, numeric score boundaries and boundary inclusivity, normalization and integration of the missed-alternative subscore, human-recognizability measurement, and empirical calibration/validation. These decisions do not constitute a validated scoring formula or implementation contract. Documentation-only update; no application code or tests included.
