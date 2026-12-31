# Chesslytics — Player Profiles & Leaderboards

**Status:** Owner-confirmed feature decisions captured during the RoastMe interview on 2026-12-30. This is a feature concept, not an implementation specification or launch commitment.

## 1. Feature summary

Chesslytics will offer player profiles that summarize a player's chess characteristics and performance across games. Users can discover other players by platform username, optionally save profiles, and compare selected profile statistics. Public profiles also expose the historical development of the statistics the player has chosen to make public.

A leaderboard system will provide competitive comparisons across defined statistical categories.

## 2. Target audience (working direction)

The initial target-audience recommendation was ambitious, regular online chess improvers, approximately 1,000–1,800 online Elo. The owner responded positively to this direction. Treat the range as a working positioning hypothesis, not a validated market boundary or a final exclusion of other player groups. Chess.com and Lichess ratings are not directly interchangeable.

## 3. Player profile — confirmed decisions

- Profiles should assess performance across the opening, middlegame, and endgame.
- Profiles should present statistics graphically.
- Candidate metrics discussed include playing style (for example aggression/defensiveness) and tactical/positional indicators such as hanging pieces.
- Users should be able to select which statistics/profile elements they want to inspect.
- Users can search for profiles using a Chess.com or Lichess username.
- Users may optionally save profiles.
- Users can compare their profile with another player's profile.
- Public visibility is opt-in: a profile is private unless the player chooses to make it public.
- Setting a profile to public is treated as consent to being found and compared; no separate comparison request is required.
- Only statistics the profile owner has made visible may be used in public comparisons.
- The owner can change the profile back to private.
- Public profiles may show historical development over time, including opening, middlegame, endgame, and other statistics the owner has made visible.
- **Primary development metric:** the player's Elo/rating history over time is the most important development indicator on the profile.
- **Separate platform histories:** Chess.com and Lichess rating histories must be displayed separately. Users can choose which platform's history to view. Do not combine the two rating curves into one.
- **Time-control filter:** users can additionally select the time control for the Elo history within the chosen platform (for example Bullet, Blitz, Rapid, and Daily/Correspondence where the platform provides that rating history).
- **Selectable date range:** users can choose the displayed period, with a maximum range of **12 months**. Shorter periods should also be selectable.
- **Milestone annotations:** the chart should automatically mark the personal Elo peak, the largest rating increase, longer periods of rating decline, and reaching notable rating thresholds (for example 1,500 or 2,000).
- **Overall error rate:** the profile should show one combined error-rate figure. Inaccuracies, mistakes, and blunders are counted together; the figure is calculated across all analyzed games rather than split by opening, middlegame, and endgame. The calculation combines error frequency and severity. Severity is weighted dynamically using the actual evaluation loss according to Stockfish rather than fixed point values per error category. To improve comparability, absolute evaluation loss is combined with position-dependent normalization. Error frequency is calculated as the number of the player's inaccuracies, mistakes, and blunders divided by all analyzed own moves, expressed as errors per 100 own moves. For cross-game aggregation, pool the counts of errors and own moves across all analyzed games before calculating the rate; longer games therefore contribute proportionally more through their greater number of own moves. Error frequency is the base metric, and a severity multiplier is applied to it. The severity multiplier is dynamic and depends on the actual Stockfish evaluation loss; no fixed severity weight is used. The severity multiplier should grow linearly relative to normalized Stockfish evaluation loss. It has no minimum value of 1 and may therefore fall below 1. At the same time, a small positive minimum should apply so every classified error contributes something to the metric. The exact slope, normalization, and value of this positive minimum remain to be defined. Error severity is weighted dynamically using the actual Stockfish evaluation loss; exceptionally large losses receive an additional weighting effect so that extreme errors contribute more strongly. The calculation still combines absolute evaluation loss with position-dependent normalization. The exact normalization formula and the additional extreme-error weighting function remain to be defined and validated.
- **Error-rate history:** the profile should also show how the overall error rate changes over time, so users can see whether it is improving or worsening. The default displayed period is the **last 30 days**. Users can select a shorter or longer period, up to a maximum of **12 months**. The history must be displayed as a **line chart**. Each line-chart data point is based on analyzed games. Multiple games analyzed on the same calendar day are combined into one daily data point. First calculate the error rate separately for each game analyzed that day; then calculate the arithmetic mean of those game-level rates. Each game therefore receives equal weight, regardless of its length.
- Individual profile elements/statistics should have granular visibility controls.
- **Per-time-control profile-statistic threshold:** a statistic for a particular time control is displayed only when at least **5 games have been analyzed in that time control**. If a time control has fewer than 5 analyzed games, hide that time control's statistics; continue displaying statistics for other time controls that independently meet the threshold. This display rule is distinct from the separate minimum of 5 analyzed games required for leaderboard eligibility.

### Standard profile view and extended statistics

- **Curated default profile:** the standard view should contain Elo development, opening strength, middlegame strength, endgame strength, tactical performance, and error rate.
- **Extended statistics:** in addition to the curated default selection, more detailed statistics should be available for advanced users.
- **Extended-statistics categories:** tactics, positional play, playing style, and game phases. These four categories are the confirmed organizing structure; the individual metrics remain to be defined.
- **Playing-style visualization:** playing-style dimensions should be visualized as a radar chart. The five confirmed dimensions are aggressiveness, defensive behavior, tactical activity, positional play, and initiative/activity. **Risk appetite was explicitly removed from the radar chart.** Each dimension uses a **0–100 scale**, where higher values mean a stronger expression of that characteristic. The radar chart is a **neutral description of playing style**, not a direct performance score: for example, a high aggressiveness value means the player tends to play aggressively, not that this is automatically good or bad. **Aggressiveness** combines direct king attacks/concrete threats with general initiative, forcing play, and sustained pressure. **Defensive behavior** combines early recognition of opponent threats and avoidance of tactical errors with active, effective defense in difficult positions. All five radar dimensions now have confirmed operational definitions; their exact calculation methods, scoring, normalization, and aggregation remain open. See `AI_TEAM/IDEAS/player-profile-radar-follow-up.md` for the confirmed definitions and the average-material-loss heatmap specification.

## 4. Leaderboards — confirmed decisions

Leaderboards should cover statistical categories such as:
- strongest opening performance;
- strongest middlegame performance;
- strongest endgame performance;
- lowest error rate;
- tactical performance;
- improvement over time.

The exact metric definitions, formulas, and category names remain to be specified and validated. For **strongest middlegame performance**, the owner confirmed a combined assessment across three dimensions: (1) move quality, (2) tactical performance, and (3) positional understanding. Each dimension receives equal weight (one third of the overall score). Positional performance combines engine evaluation with concrete positional factors: king safety, piece activity, pawn structure, and space control. The exact calculation formula, operational definitions and measurement of each factor, and aggregation across games remain open. The later formula must specifically guard against unintentionally double-counting engine evaluation, since it may contribute both to move quality and to the positional assessment. For **strongest endgame performance**, the owner confirmed that the assessment should focus on endgame-specific competencies: king activity, pawn endgames, technical conversion of winning positions, and defense of worse positions. Their weighting should be dynamic and depend on the specific endgame position and endgame type. Endgame-type recognition should combine rule-based detection with engine analysis. Exact operational definitions, detection logic, weighting, formulas, and aggregation across games remain open. For **tactical performance**, the owner confirmed a combined assessment of (1) recognizing and exploiting tactical opportunities and (2) preventing tactical errors. Both dimensions receive equal weight (50% each). Assessment should combine Stockfish analysis, recognition of concrete tactical motifs (for example forks, pins, skewers, and combinations), and evaluation of whether the player identified and used available tactical opportunities or adequately responded to threats. Exact motif definitions, detection thresholds, scoring rules, aggregation across games, and safeguards against counting the same event more than once remain open. For **strongest opening performance**, the owner confirmed the average engine evaluation of the player's own moves during the opening as the basic measure. **The opening phase ends based on the position when the game objectively transitions into the middlegame; it is not defined by a fixed move-number cutoff.** The exact algorithm for detecting this transition remains to be specified and validated. **Critical decisions receive more weight than routine development moves.** Critical decisions are identified using both (1) substantial evaluation differences among available candidate moves and (2) the actual evaluation loss of the played move compared with the best move. Exact thresholds and the weighting formula remain open. The precise aggregation/normalization method also remains to be specified and validated. **All openings are evaluated together**; there are no separate leaderboards by opening (for example, Italian Game versus Ruy Lopez). Labels such as “aggressiveness” must be backed by transparent, reproducible measurements rather than subjective AI judgements.

Leaderboards must be separated by:
- **Platform:** Chess.com and Lichess independently.
- **Rating bands:** fixed 200-point intervals, starting at 0 separately on each platform (for example, 0–199, 200–399, 400–599, and so on). **Band assignment uses the player's current rating.** Players move automatically to the corresponding band when their current rating changes.
- **Time control:** Bullet, Blitz, Rapid, and Daily. Daily means Chess.com Daily Chess and Lichess Correspondence Chess (Fernschach). The platform leaderboards remain separate.

Eligibility and activity:
- At least **5 analyzed games** are required before a player can appear in a leaderboard.
- A player must have played at least **one game in each calendar week**, measured Monday through Sunday, to count as active.
- If a player plays no game during a Monday–Sunday week, the player is removed from the leaderboard immediately after that week ends. There is **no additional grace period**; the current Monday–Sunday week is the full activity window.
- **Initial minimum sample size across metrics:** use the same threshold for every leaderboard metric at launch: **5 analyzed games**. Reassess metric-specific thresholds later using empirical tests and statistical reliability; do not introduce different thresholds before that review.
- **No additional reliability gate initially:** once a player reaches the minimum sample size, include them without a separate statistical-stability test. Display the number of analyzed games so users can judge the sample size themselves.
- **Tie-breaker:** when two players have the same value for a leaderboard metric, rank the player with more analyzed games higher.

## 5. Fairness and data-quality requirements

These are necessary design constraints inferred from the confirmed rules and should be treated as requirements to validate during specification:
- Never compare Chess.com and Lichess ratings as if they shared one rating scale.
- Keep leaderboards platform-specific.
- Keep time controls separate; performance in Bullet, Blitz, Rapid, and Daily should not be mixed.
- Display the number of analyzed games behind a statistic/ranking so users can judge sample size.
- Define every leaderboard metric precisely and calculate it from reproducible game-analysis data.
- Use current rating for 200-point band assignment; update placement automatically when the current rating changes.
- Compare opening performance across all openings in one shared leaderboard, using the confirmed average engine evaluation of the player's own opening moves as the basic measure. Opening-phase boundaries and aggregation/normalization remain open.

## 6. Open questions — not decided


- Which metrics are reliable enough to publish, and what minimum sample size is appropriate for each metric?
- What exact statistics can be selected, compared, and made public?
- How will user identity, username changes, profile ownership, privacy requests, and moderation be handled?
- Are individual games private by default? This was suggested but not explicitly decided.
- **Release timing — owner-confirmed:** Player Profiles & Leaderboards are a later extension after the first public Chesslytics release. They are explicitly out of scope for the initial MVP.

## 7. Risks and validation notes

- Five analyzed games is a low sample size for many performance metrics. The ranking should clearly disclose sample size, and category-specific higher thresholds may be needed after testing.
- Immediate removal after a missed Monday–Sunday activity week may make leaderboards less suitable for casual players or more volatile. The owner has nevertheless confirmed this rule; its product impact should be measured rather than silently changing the policy.
- Public discoverability and comparison require clear privacy controls and a straightforward way to revoke public visibility.
- Style metrics can be misleading if labels are not tied to transparent definitions.
- Elo bands alone may not guarantee fair comparison; time control, platform, game volume, and metric-specific data sufficiency also matter.
- Historical trends need enough data and consistent analysis versions to avoid presenting noise as real improvement.
- Average engine evaluations across different opening positions may not be directly comparable without a defined player-perspective convention and normalization method; validate this before implementation.

## 8. Next steps

Continue the RoastMe interview to resolve the remaining metric definitions and privacy. The release timing is settled: this feature is a later extension, not part of the first public Chesslytics release. Then prepare a complete feature dossier for owner review before treating the whole feature concept as finalized.
