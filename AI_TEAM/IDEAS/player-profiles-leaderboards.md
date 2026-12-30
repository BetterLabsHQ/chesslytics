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
- Users can search for profiles using a chess-platform username.
- Users may optionally save profiles.
- Users can compare their profile with another player's profile.
- Public visibility is opt-in: a profile is private unless the player chooses to make it public.
- Setting a profile to public is treated as consent to being found and compared; no separate comparison request is required.
- Only statistics the profile owner has made visible may be used in public comparisons.
- The owner can change the profile back to private.
- Public profiles may show historical development over time, including opening, middlegame, endgame, and other statistics the owner has made visible.
- Individual profile elements/statistics should have granular visibility controls.

## 4. Leaderboards — confirmed decisions

Leaderboards should cover statistical categories such as:
- strongest opening performance;
- strongest middlegame performance;
- strongest endgame performance;
- lowest error rate;
- tactical performance;
- improvement over time.

The exact metric definitions, formulas, and category names remain to be specified and validated. Labels such as “aggressiveness” must be backed by transparent, reproducible measurements rather than subjective AI judgements.

Leaderboards must be separated by:
- platform: Chess.com and Lichess independently;
- rating bands: groups of 200 rating points;
- time control: Bullet, Blitz, Rapid, and Daily (the user's “täglich” was interpreted as Daily Chess/correspondence chess).

Eligibility and activity:
- At least **5 analyzed games** are required before a player can appear in a leaderboard.
- A player must have played at least **one game in each calendar week**, measured Monday through Sunday, to count as active.

## 5. Fairness and data-quality requirements

These are necessary design constraints inferred from the confirmed rules and should be treated as requirements to validate during specification:
- Never compare Chess.com and Lichess ratings as if they shared one rating scale.
- Keep leaderboards platform-specific.
- Keep time controls separate; performance in Bullet, Blitz, Rapid, and Daily should not be mixed.
- Display the number of analyzed games behind a statistic/ranking so users can judge sample size.
- Define every leaderboard metric precisely and calculate it from reproducible game-analysis data.
- Consider whether rating band assignment should use current platform rating and the relevant time control; the exact rule is still open.

## 6. Open questions — not decided

- What happens to a player who misses the weekly activity requirement: immediate removal from the leaderboard, or a grace period?
- Does “Daily” specifically mean Chess.com Daily Chess and the corresponding Lichess correspondence format? This interpretation should be confirmed.
- Are the 200-point bands anchored at 0 on both platforms, and how should rating boundaries work for each platform?
- Which rating is used for eligibility and band placement: current rating, rating at game time, or a rolling average?
- How are players handled when they have fewer than five analyzed games in a particular time control?
- How many weeks of inactivity are allowed before a player is considered inactive?
- Which metrics are reliable enough to publish, and what minimum sample size is appropriate for each metric?
- What exact statistics can be selected, compared, and made public?
- How will user identity, username changes, profile ownership, privacy requests, and moderation be handled?
- Are individual games private by default? This was suggested but not explicitly decided.
- Is the profile/leaderboard feature part of the MVP or a later release? Not decided.

## 7. Risks and validation notes

- Five analyzed games is a low sample size for many performance metrics. The ranking should clearly disclose sample size, and category-specific higher thresholds may be needed after testing.
- Requiring weekly activity may improve freshness but could make leaderboards feel unstable or penalize casual players. The grace-period policy remains open.
- Public discoverability and comparison require clear privacy controls and a straightforward way to revoke public visibility.
- Style metrics can be misleading if labels are not tied to transparent definitions.
- Elo bands alone may not guarantee fair comparison; time control, platform, game volume, and metric-specific data sufficiency also matter.
- Historical trends need enough data and consistent analysis versions to avoid presenting noise as real improvement.

## 8. Next steps

Continue the RoastMe interview to resolve activity expiry/grace period, Daily Chess interpretation, metric definitions, privacy and MVP scope. Then prepare a complete feature dossier for owner review before treating the whole feature concept as finalized.
