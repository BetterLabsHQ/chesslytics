<b>Status:</b> Preliminary draft — not an approved implementation contract<br /><b>Date:</b> 2026-12-28<br /><b>Inputs:</b> DeepSeek independent prototype review; Perplexity chess/engine research; current GitHub prototype and project decisions.

## 1. Purpose and scope

This document defines a testable technical baseline for Chesslytics game analysis. It consolidates current research and review findings; it does not silently approve unresolved product or architecture choices.

Goals:

- Produce reproducible, engine-backed move evaluations.
- Normalize scores consistently across White/Black and across game states.
- Distinguish confirmed implementation facts from hypotheses requiring runtime tests.
- Keep source-platform imports separate from the shared analysis pipeline.
- Ensure AI explanations are grounded in Stockfish output and never invent evaluations.

Out of scope:

- User-uploaded PGN files or manual local-file import.
- Final approval of classification thresholds, accuracy formula, missed-opportunity rules, and numeric engine resource budgets.
- Public [Chess.com](http://Chess.com) enablement before its permission/terms gate is resolved.

## 2. Product and architecture constraints

- Lichess and [Chess.com](http://Chess.com) have equal product priority and must be investigated and developed to the same scope and quality standard.
- Use platform-specific import adapters feeding a shared canonical game schema and platform-neutral analysis pipeline.
- Do not deactivate either integration merely because the website is not publicly launched.
- [Chess.com](http://Chess.com) may be developed and internally tested, but written clarification/authorisation is required before public production use if current terms remain ambiguous. Permission is not confirmed.
- Lichess production use must also meet its documented User-Agent, serial-request, rate-limit, and data-handling requirements.
- Stockfish is the source of chess evaluations and principal variations. AI may explain engine-backed findings but must not fabricate them.
- GitHub remains the source of truth for implementation and merged code.

Proposed pipeline:

1. Platform adapter retrieves games by username.
2. Preserve the raw platform response and retrieval metadata.
3. Parse/normalize into a canonical game representation.
4. Validate legality and game metadata; deduplicate and track sync state.
5. Enqueue validated games for Stockfish analysis.
6. Store engine results separately from source-platform annotations.
7. Generate explanations and reports from validated analysis records.

This is the target architecture. The current browser-side prototype is not evidence that the production architecture is complete.

## 3. Stockfish UCI score handling

### 3.1 Score perspective

UCI <code>score cp</code> and <code>score mate</code> are reported from the engine's side-to-move perspective. Normalize every score to one explicit internal perspective before comparing positions.

Recommended internal representation:

- Store the raw UCI score and the side to move.
- Store a normalized White-perspective score.
- Derive a mover-perspective score only when needed, using the mover colour explicitly.
- Keep centipawn and mate scores as distinct typed values; do not coerce mate into an ordinary centipawn value in storage.

For centipawns, if the side to move is Black, invert the sign to obtain White's perspective. If White is to move, retain the sign.

### 3.2 Mate scores

Mate values represent mate distance in moves, not centipawns. Preserve the signed mate value and its original perspective. Normalize the mating side/losing side before mapping it to any probability or classification scale.

For display or a bounded probability transform, map a confirmed forced win/loss to the appropriate positive/negative ceiling only after perspective normalization. Do not treat <code>mate 0</code>, <code>bestmove (none)</code>, or a missing score as an ordinary zero-centipawn evaluation.

### 3.3 Bounds and missing scores

- UCI lowerbound/upperbound scores are bounds, not exact evaluations. Mark them explicitly and exclude them from ordinary exact-score comparisons unless the comparison logic accounts for the bound.
- Never initialize an absent score to 0 cp and silently accept it as a valid evaluation.
- If no valid score is received before bestmove/timeout/engine failure, return a typed analysis failure or incomplete result.
- Record depth, seldepth, nodes, MultiPV index, bound flags, and engine build for each accepted result.

### 3.4 Terminal positions and draws

The chess-rules layer must identify checkmate, stalemate, insufficient material, repetition, and move-count draw conditions. A PGN result header alone is not sufficient to infer the evaluation of every position.

Pass the complete move history to Stockfish using the UCI position command where possible; Stockfish documentation notes that move history is required for correct threefold-repetition detection. The application rules layer remains responsible for complete game-state semantics and platform result metadata.

## 4. Win-probability mapping

The prototype currently uses a Lichess-style logistic transform:

<code>Win%(cp) = 100 / (1 + exp(-0.00368208 × cp))</code>

This is a transparent baseline, not an approved Chesslytics model. It was fitted to a particular population and engine scale and does not directly represent an individual human player's real-world win chance. Stockfish's own WDL model is based on engine-vs-engine data and must not be presented as human win odds.

Requirements:

- Define the score scale and perspective before applying the transform.
- Clamp or explicitly handle extreme values and mate scores.
- Version the formula and document its source, calibration population, and limitations.
- Benchmark it against the bundled Stockfish 18 Lite build and representative human games before approval.
- Keep engine WDL, platform expected-points models, and Chesslytics Win% as distinct concepts.

## 5. Evaluation loss and move classification

### 5.1 Candidate methods

<b>Method A — consecutive-position comparison:</b> compare the normalized evaluation before and after the played move. This resembles the Lichess-style approach and is relatively inexpensive, but separate searches can introduce evaluation noise.

<b>Method B — best-versus-played from the same pre-move position:</b> compare the engine's best continuation with the played move from the same starting position. This can reduce some cross-search inconsistencies but costs additional engine work. Consider it as a benchmark or targeted second pass, not an assumed requirement.

**Owner-confirmed method:** use Method B. Compare the engine's best continuation with the played move from the exact same pre-move position. This is the selected concept-level comparison method; its search budget and runtime trade-offs still require benchmarking.

### 5.2 Units and thresholds

The current prototype classifies drops at 5, 10, and 20 percentage points of its Win% scale. These values are not currently approved.

Important distinction:

- Lichess publishes thresholds in its own winning-chances/Win% framework; its commonly cited 5/10/15 percentage-point interpretation is not identical to [Chess.com](http://Chess.com)'s model.
- [Chess.com](http://Chess.com) publishes expected-points classification bands (0.05–0.10 inaccuracy, 0.10–0.20 mistake, at least 0.20 blunder) using a rating-conditioned model. These are not interchangeable with raw Win% percentage-point drops.
- Do not claim that the prototype's 5/10/20 thresholds reproduce either platform.

Before approval, specify:

- Evaluation unit and player perspective.
- Classification boundaries and boundary inclusivity.
- Treatment of forced moves, mate transitions, terminal positions, and bound scores.
- Whether thresholds vary by rating, game phase, or position context.
- Formula/model version and calibration dataset.

## 6. Accuracy

The prototype currently computes per-move accuracy using:

<code>Accuracy(drop) = 103.1668 × exp(-0.04354 × drop) − 3.1669</code>

and takes an arithmetic mean over a player's moves.

This is not equivalent to Lichess game accuracy. Lichess documents a more involved method using sliding windows/volatility and a harmonic mean; its public explanation and source implementation should be pinned to a specific revision before any attempt to reproduce it. The public formula and implementation details must be compared carefully, including any uncertainty bonus.

Open design questions:

- Use a transparent Chesslytics-specific metric or reproduce a pinned public method?
- How should game length, forced moves, position difficulty, and outlier moves affect aggregation?
- Should the UI show a percentage, a rating-conditioned measure, or a descriptive label?
- How will the metric be calibrated and versioned?

Do not describe the current arithmetic mean as Lichess accuracy or [Chess.com](http://Chess.com) CAPS2.

## 7. Missed opportunities

A missed opportunity is a product-level concept that needs a precise, testable definition. A candidate definition is: an opponent error creates or preserves a meaningful advantage, but the player fails to choose a move that retains or increases that advantage.

Before implementation, define:

- Which side's opportunity is measured.
- Minimum advantage/swing and confidence thresholds.
- Whether the best move must be unique or whether equivalent moves count.
- How to treat forced moves, tactical sequences, mate threats, and noisy evaluations.
- Whether a second MultiPV/searchmoves pass is justified for flagged positions.

Do not infer a missed opportunity from a single noisy evaluation swing. Validate the rule against curated positions and complete games.

## 8. Engine configuration and reproducibility

- MultiPV 1 should be the default for best-move strength; higher MultiPV values can weaken the search allocated to the top line.
- Do not enable MultiPV greater than 1 for every position without evidence. Test targeted candidate-move analysis separately.
- Compare fixed-depth and fixed-node budgets. A fixed node budget may improve resource-budget comparability but does not guarantee identical outputs across hardware, engine builds, or thread settings.
- Record engine version/build, NNUE network, depth, seldepth, nodes, threads, hash, MultiPV, search limit, score type, bound flags, and analysis timestamp.
- Pin the actual bundled engine version. Research about Stockfish 19/current master must not automatically be applied to the prototype's Stockfish 18 Lite build.


### 8.1 Approved Chesslytics engine strategy (Decision 03 — 2026-12-29)

- Use a hybrid, staged analysis model.
- Run a consistent baseline analysis for every eligible move. MultiPV 1 remains the starting default for this baseline in the current draft; benchmark evidence may justify changing it.
- After the baseline pass, select only objectively flagged critical positions for a deeper second pass. Critical-position triggers must be explicit, measurable, versioned, and validated against curated positions and complete games.
- The deeper pass may allocate additional search effort and examine candidate continuations where justified. The exact second-pass method is not fixed by this decision.
- Do not set arbitrary numeric limits. Choose baseline and deeper-pass depth, node, and/or time budgets only after benchmarking analysis quality, consistency, runtime, and resource cost on the target engine build and representative environments.
- Preserve the baseline result and record any deeper-pass result separately, including the engine build and search parameters. A deeper pass must not silently disguise an incomplete or invalid baseline result.

### 8.2 Partial analysis and timeout retry (Decisions 01–02 — 2026-12-29)

- A game analysis may complete as a partial analysis when one or more move results remain unavailable.
- Mark every unavailable move clearly (for example, `Analysis Unavailable`), show the completed/total count, and label aggregate metrics such as Accuracy as incomplete.
- Never substitute a missing or invalid engine result with a default score such as 0 cp. Do not present a partial result as a complete game analysis.
- An individual move-analysis timeout triggers exactly one automatic retry for that move.
- If the retry also fails, mark that move unavailable and continue analysing the remaining moves. Do not retry indefinitely.
- Non-timeout invalid results and engine errors must remain typed failures/incomplete results; they must not be silently accepted as successful evaluations.

## 9. Prototype findings to validate

The current prototype review identified these implementation facts or risks:

| Finding | Current evidence | Required follow-up |
| --- | --- | --- |
| UCI initialization may send <code>uci</code> and <code>isready</code> without waiting for <code>uciok</code> | Static code review | Verify handshake sequencing in browser runtime |
| Missing score can default to 0 cp | Static code review | Treat as incomplete/error; test no-score and timeout paths |
| Fixed depth 12, single-PV flow | Static code review | Benchmark search quality and runtime |
| WASM preflight checks HEAD/content type | Static code review | Test real hosting MIME types and HEAD behavior |
| Draw handling is partial | Static code review | Test agreement draw, repetition, move-count draw, stalemate and insufficient material |
| API import has limited history and no robust 429 backoff | Static code review | Implement/test pagination, checkpointing, Retry-After and retries |
| Browser directly fetches both platform APIs | Static code review | Reconcile with DEC-004 server-side proxy target before production |
| Per-move accuracy uses arithmetic mean | Static code review | Decide and validate aggregation |
| Engine message handler/timeout cleanup may be fragile | Static review risk | Test cancellation, timeout, overlapping requests and cleanup |
| <code>chess.js</code> named export/runtime integration | Not conclusively verified | Import the actual module in browser/runtime and inspect exports |

Positive static observations:

- Side-to-move to White-perspective sign normalization appears mechanically correct.
- Mate sign handling and score-loss sign logic appear consistent on static inspection.
- The prototype uses textContent rather than innerHTML in reviewed rendering paths.
- Position replay includes FEN plus move history.

These are static-review observations, not runtime test results.

## 10. Required validation matrix

| ID | Test | Expected result |
| --- | --- | --- |
| T-01 | Import <code>chess.js</code> and inspect named exports | Runtime confirms the expected Chess export |
| T-02 | Parse PGN and inspect verbose history | Legal, complete move sequence and metadata |
| T-03 | Load worker and WASM over HTTP | Engine initializes and responds |
| T-04 | UCI handshake | Wait for <code>uciok</code>, then <code>readyok</code> |
| T-05 | Empty move list / initial position | Valid position command and result |
| T-06 | WASM MIME and HEAD variations | No false deployment rejection |
| T-07 | No score before bestmove / timeout | Typed incomplete/error result, never 0 cp |
| T-08 | Promotion and bestmove formatting | Legal move parsing and matching |
| T-09 | Checkmate and mate-in-N | Correct signed mate semantics |
| T-10 | Stalemate and insufficient material | Correct terminal draw state |
| T-11 | Threefold repetition with full history | Correct repetition handling |
| T-12 | Agreement draw / 50-move rule | Correct rules-layer result |
| T-13 | HTTP 429 and Retry-After | Controlled backoff; no request storm |
| T-14 | Cancellation and engine timeout | Handler cleanup and recoverable state |
| T-15 | Equal best moves / forced move / quiet blunder | Stable classification and no false missed opportunity |
| T-16 | Curated benchmark positions and complete games | Reproducible, documented evaluation outcomes |

No test in this table is claimed to have been run as part of this document.

## 11. Acceptance criteria

The analysis subsystem is not ready for production until:

- Engine initialization, UCI sequencing, module exports, worker/WASM loading, and failure handling pass runtime tests.
- Score perspective, mate handling, bounds, and terminal states are covered by automated tests.
- The move-loss method, classification thresholds, accuracy formula, and missed-opportunity definition are explicitly approved and versioned.
- Benchmark positions and complete games produce reproducible results under a pinned engine configuration.
- The hybrid baseline/deeper-pass strategy is tested on curated positions and complete games; critical-position triggers are measurable and versioned, and numeric budgets are justified by recorded quality, consistency, runtime, and resource-cost results.
- Partial-analysis behavior and the one-retry timeout policy are covered by automated tests, including unavailable-move labeling, completion counts, incomplete aggregate metrics, and continuation after a failed retry.
- Import adapters for Lichess and [Chess.com](http://Chess.com) meet the same contract and error-handling standards.
- The production import architecture matches the approved server-side/shared-pipeline design.
- Platform-specific API and permission gates are satisfied before public enablement.

## 12. Open decisions

1. Define and benchmark the search budget for the confirmed Method B comparison (best-versus-played from the same pre-move position).
2. Define numeric score boundaries and thresholds for the owner-confirmed ordered classification scale, with explicit units.
3. Choose and version the game-accuracy model and aggregation method.
4. Define missed-opportunity criteria and validation set.
5. Benchmark and choose the exact baseline and deeper-pass resource budgets (depth, nodes, and/or time) for the pinned engine build and target environments.
6. Define and validate objective critical-position triggers and the deeper-pass procedure, including whether targeted candidate analysis or MultiPV changes are justified.
7. Confirm exact storage and pipeline architecture in implementation design.

<b>Decision status:</b> Decisions 01–03 in Sections 8.1–8.2 are approved product/quality policies. The remaining items in Section 12 are still open and must be resolved through explicit decisions and benchmark evidence. This document remains a preliminary technical specification, not a blanket approval of every proposed implementation detail.

### 5.3 Owner-confirmed move-classification concept (2026-12-31)

The project owner confirmed the following concept-level principles. They do not yet define the final mathematical formula or implementation contract.

- **Two equally weighted dimensions (50/50):**
  1. **Objective evaluation loss:** how strongly the played move deviates from Stockfish's best move / best continuation in the position.
  2. **Human move-finding difficulty:** how difficult it is for a human player to identify the best move.
- **Difficulty inputs:** combine (a) the number of plausible candidate moves and how distinguishable the best move is, and (b) the calculation depth / precision of the continuation needed to identify the move.
- **Rating-relative difficulty:** assess human move-finding difficulty relative to the player's Elo strength. The same position/move may therefore have different difficulty for players at different rating levels.

**Still open — do not infer from the confirmed principles:**

- Exact operational scales and normalization for candidate-move complexity and calculation depth.
- How to estimate difficulty reliably from Stockfish analysis and/or human-game evidence, including how to avoid treating search depth alone as proof of human difficulty.
- Exact Elo conditioning model and the data needed to calibrate it.
- Exact quantitative forced-move adjustment, mate-transition handling, and operational confidence criteria for engine uncertainty. The two dimensions are combined by averaging their separately normalized 0–100 scores. Only Stockfish's first-ranked move is treated as best; alternative moves are not automatically treated as equal-best.
- Final classification labels, boundaries and thresholds remain unapproved.
- The evaluation-loss comparison method is confirmed as Method B (best-versus-played from the same pre-move position); its search budget and runtime implications remain to be benchmarked.

These decisions are concept-level and must not be presented as a completed or validated scoring formula.


### 5.4 Owner-confirmed evaluation-loss model (2026-12-31)

The project owner confirmed the following additional move-classification decisions:

- **Comparison method: Method B — best versus played.** Compare the engine's best continuation with the move actually played from the exact same pre-move position.
- **Evaluation unit: Expected Points.** Express the objective loss as the difference in expected points between the best continuation and the played move.
- **Rating conditioning: use the player's Elo at the time of the game.** Do not substitute the player's current rating when evaluating historical games.
- **Context-sensitive classification:** adopt the general principle used by Chess.com that move quality should be interpreted using a rating-conditioned expected-points model, rather than treating raw centipawn loss as a universal classification threshold. This is a Chesslytics design decision, not a claim that Chesslytics reproduces Chess.com's proprietary model or exact thresholds.
- **Separate human-difficulty dimension remains unchanged:** it is already owner-confirmed as 50% of the combined concept, alongside 50% objective evaluation loss. Difficulty is relative to the player's Elo and uses plausible candidate-move complexity plus required calculation depth/precision.

Still open: exact candidate-move and calculation-difficulty scales and normalization for the human-difficulty dimension; classification labels and boundaries; and edge-case handling (forced moves, mate transitions, terminal positions and engine uncertainty). The mathematical combination of the two dimensions and linear normalization of objective Expected-Points loss are owner-confirmed in Section 5.6. Expected-Points calibration and the first-ranked-best-move policy are owner-confirmed in Section 5.5. No unapproved prototype thresholds are promoted to decisions.


### 5.5 Owner-confirmed calibration and best-move selection (2026-12-31)

The project owner confirmed the following additional decisions:

- **Expected-Points calibration strategy:** begin with a provisional rating-dependent model. Once Chesslytics has sufficient data from human games, calibrate the model against those observed games. The provisional model is not considered final or empirically validated.
- **Human-difficulty subfactor weighting:** plausible-candidate complexity and required calculation depth/precision each contribute 50% of the human-difficulty dimension.
- **Best-move selection:** only Stockfish's first-ranked move is treated as the best move. Other moves receive an objective loss according to their Expected-Points difference from that first-ranked move; they are not automatically treated as equivalent best moves merely because their evaluations are close.

These decisions do not define the exact provisional Expected-Points function, calibration sample-size requirement, search configuration, human-difficulty scales/normalization, or classification thresholds. Those remain open. The combination formula and objective-loss normalization are confirmed in Section 5.6.


### 5.6 Owner-confirmed score combination and candidate plausibility (2026-12-31)

The project owner confirmed the following additional decisions:

- **Combined score:** normalize objective evaluation loss and human move-finding difficulty to a 0–100 scale, then take their arithmetic mean with equal 50/50 weighting: combined score = 0.5 × objective score + 0.5 × human-difficulty score.
- **Objective-loss normalization:** use a linear conversion of Expected-Points loss to 0–100. A difference of 0.10 Expected Points maps to 10 points; 0.50 maps to 50 points; 1.00 maps to 100 points. Formula: objective score = 100 × (Expected Points of Stockfish's first-ranked move − Expected Points of the played move). This assumes the Expected-Points difference lies in the 0–1 range.
- **Plausible candidate moves:** identify candidates using both Stockfish's assessment and humanly recognizable ideas, motifs, or plans. Neither engine evaluation alone nor human plausibility alone is sufficient.

Still open: exact operational scales and normalization for human move-finding difficulty; objective criteria for candidate plausibility; exact provisional Expected-Points conversion and calibration sample size; Method B search budget; classification labels/boundaries; and edge cases including forced moves, mate transitions, terminal positions, and engine uncertainty.

These are owner-confirmed concept decisions, not a validated or production-ready scoring implementation. No application tests were run for this documentation update.


### 5.7 Owner-confirmed forced-move treatment (2026-12-31)

The project owner selected a combined treatment for forced moves in the human move-finding difficulty model:

- A forced move's limited number of plausible alternatives should reduce the candidate-choice complexity component.
- The move must not automatically be treated as easy. The calculation-depth and variation-complexity component may still increase its difficulty when the necessary solution is hard to calculate or recognize.
- Therefore, forced moves are assessed through both existing human-difficulty components; they are not assigned a blanket zero difficulty and are not exempted from the normal model.

The exact quantitative adjustment for forced moves remains open. The operational concept for identifying forced moves and the treatment of uncertainty are clarified in Section 5.8. This remains a concept-level decision, not a validated scoring rule.


### 5.8 Owner-confirmed forced-move recognition and engine uncertainty (2026-12-31)

The project owner confirmed the following additional decisions:

- **What qualifies as a forced move:** a position is conceptually forced when only one move keeps the position adequately viable or preserves a decisive advantage, even if several legal moves exist. The definition is based on the consequences of the alternatives, not simply the number of legal moves.
- **Legal-move coverage:** check all legal moves when determining whether a position is forced. However, only moves that qualify as plausible human candidate moves contribute to the human move-finding difficulty score.
- **Adequate viability:** combine the Expected-Points loss with a tactical assessment of the resulting position. Expected-Points loss alone is insufficient to determine whether an alternative keeps the position practically viable.
- **Uncertain Stockfish evaluations:** explicitly mark uncertain engine assessments and do not use them to make a definitive forced-move classification.

Still open: quantitative thresholds for adequate viability; the tactical criteria and confidence requirements; how engine uncertainty is detected and calibrated; the quantitative adjustment to candidate-choice complexity; and the exact search budget/analysis procedure. These are concept-level decisions and do not constitute a validated forced-move classifier.


### 5.9 Owner-confirmed adequate-viability assessment (2026-12-31)

The project owner confirmed the following additional decisions for deciding whether an alternative move keeps a position adequately viable:

- **Empirical calibration:** do not set a fixed Expected-Points-loss cutoff or an Elo-specific cutoff in advance. Calibrate the adequate-viability boundary empirically using Expected-Points loss together with tactical assessment.
- **Initial weighting:** give Expected-Points loss and tactical assessment equal weight (50/50) as the initial calibration starting point. This is a provisional design weight, not an empirically validated optimum.
- **Tactical evidence:** determine the tactical assessment using both Stockfish principal variations/evaluations and predefined tactical criteria, such as mating threats, impending material loss, and forced combinations. Neither source alone is sufficient.

Still open: the exact Expected-Points and tactical subscales; how predefined tactical criteria are detected and scored; how the two 50/50 inputs are normalized and combined for calibration; what empirical dataset and sample size are sufficient; the confidence rule for uncertain engine output; and the resulting quantitative adequate-viability boundary. These decisions do not define a validated forced-move classifier. No application tests were run for this documentation-only update.


### 5.10 Owner-confirmed tactical-assessment weighting and conflict handling (2026-12-31)

The project owner confirmed the following additional decisions for the tactical component of adequate-viability assessment:

- **Evidence weighting:** Stockfish principal variations/evaluations and predefined tactical criteria each contribute 50% to the tactical assessment. This is the initial design weighting and is not yet empirically validated.
- **Strong disagreement:** when the engine-based assessment and the predefined tactical assessment strongly contradict one another, mark the combined assessment as uncertain and do not make a definitive forced-move classification from it. Do not resolve a material conflict by averaging it away.
- **Conflict detection:** identify strong disagreement using both (a) a numerical discrepancy between the two assessments and (b) the presence of defined critical tactical events, such as an immediate mating threat or unavoidable material loss. The conflict rule therefore combines a quantitative discrepancy check with event-based safeguards.

Still open: the exact scales and normalization for both evidence sources; numerical discrepancy thresholds; the taxonomy and detection rules for critical tactical events; how event severity affects the conflict decision; and empirical validation of the 50/50 weighting and uncertainty policy. This remains a concept-level policy, not a validated classifier. No application tests were run for this documentation-only update.


### 5.11 Owner-confirmed aggregation of multiple tactical events (2026-12-31)

The project owner confirmed the following additional rules for aggregating predefined tactical evidence within the tactical assessment:

- **Severity and immediacy:** assess each critical tactical event using both its severity and how immediate the consequence is.
- **Multiple concurrent events:** consider all relevant events, but apply diminishing additional weight so that several events do not inflate the tactical assessment disproportionately.
- **Connected events:** recognize causally connected events as one tactical sequence and assess the sequence as a whole, rather than counting each consequence as an independent full-strength event. For example, a mating threat that forces a defensive move and thereby leads to material loss should not be double-counted as unrelated events.

Still open: the exact severity/immediacy scales and weights; the diminishing-weight aggregation function; how to identify causal links and sequence boundaries; how to score a sequence containing multiple event types; and empirical validation against curated positions and complete games. These are concept-level decisions, not a validated tactical scoring algorithm. No application tests were run for this documentation-only update.


### 5.12 Owner-confirmed critical tactical-event severity model (2026-12-31)

The project owner confirmed the following additional rules for scoring critical tactical events:

- **Severity/immediacy weighting:** give event severity and immediacy equal weight (50/50).
- **Severity evidence:** assess severity using both concrete material consequences and the broader impact on the position, including mating threats and strategic/positional consequences.
- **Severity scale:** maintain an internal continuous 0–100 severity score and present it to users through four descriptive levels: Low, Medium, High, and Critical.

Still open: the exact severity subscales and normalization; how material and broader positional consequences are combined; how immediacy is quantified; the numeric boundaries between the four display levels; and empirical validation. These are concept-level decisions, not a validated tactical scoring algorithm. No application tests were run for this documentation-only update.


### 5.13 Owner-confirmed naming direction for move classifications (2026-12-31)

The project owner confirmed the following naming constraints for Chesslytics move classifications:

- Use six distinct Chesslytics classifications with original names; do not simply rename or reproduce another chess platform's taxonomy.
- Names must be in English.
- Naming style is modern and distinctive, with subtle chess-related identity.
- Use a hybrid of creativity and intuitive meaning: names should be memorable while giving users a reasonable first impression of move quality. Short descriptions/tooltips may explain precise meanings.
- Develop an independent Chesslytics taxonomy and visual language. Do not copy Chess.com's category set, distinctive visual identity, color/icon mapping, or category presentation.

The currently accepted five names and the additional Book Move marker are recorded in Section 5.14 and the companion naming brief. The six names are owner-confirmed. Final category mapping/order, exact definitions, thresholds, and symbols remain open. A preliminary owner-confirmed color direction is recorded in Section 5.16; production UI treatment and accessibility validation remain open. This is a naming direction, not a final taxonomy or implementation contract.



### 5.14 Owner-confirmed initial classification names and Book Move rule (2026-12-31)

The project owner confirmed the following naming and product decisions:

- **Six-classification naming:** all six names are accepted: **Foresight**, **Masterful**, **Precise**, **Solid**, **Dubious**, and **Disastrous**. The previously suggested name **Costly** is explicitly rejected.
- **Naming status:** the five names are accepted preferences, but their final category mapping, ordering, exact definitions, and scoring boundaries are not yet approved. The independent Chesslytics naming and visual-design constraints in Section 5.13 remain in force.
- **Book Move:** this is an additional marker and does not replace or count as one of the six move-quality classifications.
- **Database requirement:** mark a move as Book Move only when the configured opening database contains the played move as a continuation from the exact position reached by the concrete preceding move sequence. A move appearing elsewhere in the database, or being generally known in opening theory, is insufficient without the position/sequence match.

Still open: the category-to-name mapping and ordering; exact category definitions and thresholds; final symbol/UI treatment; and the opening database/provider, coverage, update policy, transposition handling, and technical matching details. The preliminary color direction is recorded in Section 5.16. This is a concept-level product decision, not a complete implementation contract. No application tests were run for this documentation-only update.


### 5.15 Owner-confirmed sixth classification: Disastrous (2026-12-31)

The project owner selected **Disastrous** as the sixth move-classification name. The six-name set is now complete at the naming level: **Foresight**, **Masterful**, **Precise**, **Solid**, **Dubious**, and **Disastrous**. The previously rejected name **Costly** remains rejected.

The owner confirmed that Disastrous may cover both:
- An exceptionally severe objective move error.
- A move that substantially destroys a previously winning position.

For the second case, the classification may apply when the move significantly reduces the player's winning advantage even if the player remains better, and it may also apply when the position becomes approximately equal. It is not limited to moves that turn a win into a loss.

The assessment should combine:
- The loss in Expected Points (EP).
- The change in win probability, using a rating-conditioned perspective that accounts for the player's Elo strength.

The exact quantitative definition of "significantly reduces", the calibration model, and the threshold for Disastrous remain open. This is a confirmed product concept, not a validated scoring rule or implementation contract. No application tests were run for this documentation-only update.

### 5.16 Owner-confirmed preliminary move-classification color direction (2026-12-31)

The project owner approved the following preliminary color direction for the six move classifications and the separate Book Move marker. These values document a design draft for review; they are not yet a production UI implementation contract.

| Classification / marker | HEX | Design direction |
| --- | --- | --- |
| Foresight | `#7200FF` | Strong, vivid violet |
| Masterful | `#C45BEB` | Lighter lilac / purple |
| Precise | `#43A879` | Mid green |
| Solid | `#A8C96A` | Lighter yellow-green |
| Dubious | `#FFC371` | Apricot |
| Disastrous | `#FF0000` | Bright signal red |
| Book Move | `#FFFFFF` | White; separate marker, not a seventh quality classification |

The owner requested a tonal progression from Precise through Solid that transitions naturally into the apricot used for Dubious. The selected green-to-apricot stops are a preliminary visual proposal and may be refined after viewing them in the actual interface.

The color direction is based on an independently developed Chesslytics visual language; it must not copy another chess platform's category colors or presentation. The generated preview is illustrative only. It does not establish exact rendering, contrast, accessibility, dark/light theme behavior, gradients, or implementation details.

Still open: final category-to-score mapping and boundaries; accessibility/contrast validation; exact UI rendering and theme behavior; and whether intermediate gradient stops or additional shades are needed. No application code or tests are included in this documentation decision.


## 5.17 Owner-confirmed move-classification icon design system (2026-12-31)

The project owner confirmed the following icon-system direction:

- **System approach:** use a hybrid system with one consistent Chesslytics visual foundation and distinct motif shapes for each classification.
- **Visual language:** minimalist geometry with subtle chess-related details.
- **Personality:** balanced, modern, and premium; avoid a playful or aggressively styled appearance.
- **Construction:** primarily clear outline icons, with selectively filled elements for emphasis.

### Accepted icon motifs

| Classification / marker | Icon motif | Role |
| --- | --- | --- |
| Foresight | An eye with a subtle chess reference | One of the six move-quality classifications |
| Masterful | A crown | One of the six move-quality classifications |
| Precise | A target / bullseye | One of the six move-quality classifications |
| Solid | A shield | One of the six move-quality classifications |
| Dubious | A question mark | One of the six move-quality classifications |
| Disastrous | A broken chess piece | One of the six move-quality classifications |
| Book Move | An open book | Separate opening-theory marker, not a seventh quality classification |

The motifs are owner-approved concepts. Their exact geometry, chess details, stroke widths, proportions, and filled-versus-outline balance are not yet a production icon specification.

### Relationship to the preliminary palette

Use the preliminary owner-confirmed color direction in Section 5.16 when preparing previews. The icon motifs and colors should be evaluated together, but the palette remains a design draft rather than an approved production implementation contract.

### Still open

- Exact visual construction and distinctive details for each icon.
- Consistent icon dimensions, stroke widths, corner treatment, and optical alignment.
- How to render the white Book Move marker with sufficient contrast on both light and dark surfaces.
- Accessibility and contrast validation, including color-independent recognition.
- Final component treatment and behavior in the actual interface.

This is an owner-confirmed visual direction, not a completed UI implementation. No application code or tests were included in this documentation-only decision.


## 5.18 Owner-confirmed classification order and missed-stronger-alternative weighting (2026-12-31)

The project owner confirmed the following additional classification principles:

- **One ordered scale:** the six move classifications form one continuous ordered quality scale, from strongest to weakest: **Foresight → Masterful → Precise → Solid → Dubious → Disastrous**. This confirms the order, not numeric score boundaries or thresholds.
- **Solid as the neutral midpoint:** Solid represents an ordinary, sound move without a notable special strength or meaningful error. A slight improvement may still fit Solid; the owner did not confirm that slight inaccuracies should be included in Solid.
- **Missed stronger alternative:** when the played move is itself solid/good but a substantially stronger alternative was overlooked, the assessment must consider both how strong the missed alternative was and how difficult it would have been for the player to find it at their Elo level.
- **Missed-alternative weighting:** within this specific missed-stronger-alternative assessment, give **35%** weight to the objective quality/strength of the missed alternative and **65%** to its human recognizability (difficulty of finding it for the player at the relevant Elo).

The 35/65 weighting is a separate rule for evaluating missed stronger alternatives. It does not replace or alter the previously confirmed 50/50 weighting between the overall objective evaluation-loss dimension and the overall human move-finding-difficulty dimension.

Still open: exact operational definitions of the six labels; numeric score boundaries and inclusivity; how the missed-alternative subscore is normalized and integrated into the wider classification model; how to operationalize human recognizability; and empirical calibration/validation. These are concept-level decisions, not a validated scoring formula or production implementation contract. No application code or tests are included in this documentation update.
