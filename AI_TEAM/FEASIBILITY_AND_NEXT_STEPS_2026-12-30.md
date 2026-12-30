# Chesslytics — Next Steps After Feasibility Review
**Date:** 2026-12-30  
**Status:** Planning document; no tasks dispatched and no production decisions made by this document.

## Executive summary
Chesslytics is technically feasible, but not production-ready. Main blockers: unresolved Chess.com permission for the specific commercial/automated AI use; Figma Make's concrete backend/deployment setup, data region, GitHub workflow and future costs still need verification; no complete production architecture/database/auth/persistence decision; incomplete proof of engine/import reliability; privacy and account-ownership controls for profiles; ongoing hosting/AI/analysis costs; GPLv3, trademark, minors/contracts and public-site compliance.

## 1. First: Claude must complete the three already-confirmed assignments
The project owner explicitly confirmed three distinct active Claude workstreams. Keep them separate; do not insert a fourth task or infer that Claude has started/completed anything without evidence.

### Task 1 — Engine Correctness & Reliability
- Evidence-based investigation and implementation plan for score/mate validity, UCI handshake, bestmove validation, worker/request lifecycle, terminal positions and draw rules.
- Include exact file/function references, test cases and expected outcomes, dependencies, implementation order and owner decisions.
- **Read-only:** no code/docs changes, commits, pushes or PRs.

### Task 2 — Implement Game-Analysis Prototype Based on Final Copilot Review
- Implement approved fixes for import validation/error handling, engine-score correctness, partial analysis, exactly one timeout retry, UCI/worker lifecycle, terminal/draw handling and tests.
- Work on dedicated `feature/game-analysis-import`; open PR against `main`; do not merge.
- €0 budget; no paid services or unapproved framework/hosting assumptions.
- Preserve Chess.com development/internal-test integration. Chess.com and Lichess remain equal product priorities; public Chess.com enablement remains separately permission-gated.
- Verify the target branch exists and is current before work; a branch name in a prompt is not proof of existence.

### Task 3 — CH-013 Existing Prototype Technical Audit
- Inspect the actual ZIP `codes/gamereview/chesslyt-analyse-gefixt.zip`, verify archive existence/integrity, inspect actual source, imports, Stockfish, classifications, security, tests and licenses; compare with current `main`, research branch and Notion decisions.
- Only permitted edits: `AI_TEAM/PROTOTYPE_AUDIT.md` and CH-013 status in `AI_TEAM/TASK_BOARD.md`.
- Dedicated branch from verified `research/ch-001-002-import-apis`; PR back to that research branch, not `main`.
- CH-014 remains a separate independent DeepSeek review.

### Completion and review gate
1. Wait for all three deliverables; do not mark any task complete based on an assignment record.
2. Review each separately against then-current GitHub and Notion.
3. Task 1: assess evidence and plan. Task 2: inspect diff, architecture, tests actually run and PR. Task 3: verify ZIP inspection, findings and restricted file list.
4. Record conflicts, untested claims and remaining risks.
5. Do not merge any PR without explicit owner approval. Keep Claude waiting for review until deliverables have been checked.

Task 1's read-only restriction applies to Task 1 only; it does not override the separately authorized scopes of Tasks 2 and 3.

## 2. Subsequent phases — only after Claude's work is reviewed

### Phase A — Consolidate technical findings
- Combine the three deliverables and reconcile CH-013 findings with current prototype and decisions.
- Produce one consistent, versioned game-analysis specification and prioritized fix/test plan.
- Keep unapproved architecture choices and unresolved owner decisions open.

### Phase B — Complete the Figma Make production setup
- Figma Make is the chosen platform. Verify the concrete publishing configuration, app/backend architecture, GitHub source-of-truth workflow, code exportability, data region, authentication, privacy, cost and lock-in. Do not reopen the Figma Sites decision.
- Decide which backend/database/authentication components are still needed alongside Figma Make; keep any unresolved choices explicit.
- Decide hosting, database, accounts, persistence, deletion/export and permissions.
- Compare browser/WASM Stockfish with server-side analysis using real runtime/device/cost measurements.

### Phase C — Legal and privacy gates
- Obtain written Chess.com clarification for commercial PubAPI use in user-initiated engine analysis, AI explanations, derived metrics, storage, profiles and leaderboards.
- Design GDPR data minimisation, lawful bases, retention/deletion, rights handling, processor agreements, international transfers and security.
- Verify account ownership before public profiles; implement explicit visibility and revocation; minimise opponent data.
- Document Stockfish/chess.js license compliance and trademark clearance.
- Before public beta review imprint, device-storage/cookie consent, AI transparency and safeguards for minors.
- Involve legal guardians and qualified advice for provider contracts, payments and business activity.

### Phase D — Stabilize and test the core product
- Establish reliable username-based imports for both platforms and the shared canonical game model.
- Prove engine correctness, move classifications, partial results and error handling with test games.
- Run end-to-end, browser, mobile-device and load tests.
- Only after reliable analysis, expand progress reports, recurring weaknesses, opening stats and training suggestions.

### Phase E — Specify profiles and leaderboards later
- Continue RoastMe to decide rating-band placement, metrics, sample thresholds, identity checks and MVP scope.
- Do not assume five games is statistically sufficient for every metric.
- Define Daily/correspondence activity so genuine ongoing games are counted fairly.
- Publicly enable profiles/leaderboards only after identity, privacy and data-quality checks.

### Phase F — Cost model and launch
- Measure CPU time, tokens per explanation, database growth, import frequency and expected users.
- Verify provider terms, age/contract requirements and commercial-use eligibility.
- Before public beta: security/privacy review, imprint, consent, support/reporting, backups, monitoring and deployment checks.
- Launch only after explicit owner approval.

## 3. Feasibility findings and blockers

| Area | Finding / required action |
|---|---|
| Lichess import | Commercial use broadly allowed subject to API rules/licensing; implement serial requests, User-Agent, rate-limit/backoff, streaming/checkpoints and validation. |
| Chess.com import | PubAPI help page and User Agreement leave uncertainty for Chesslytics' commercial automated/AI use. Written clarification before public production. Preserve internal development/test integration. |
| Stockfish | Feasible; browser WASM shifts compute to devices, backend adds CPU cost. Runtime and correctness tests required. Observe GPLv3 source/notice obligations. |
| AI explanations/coach | Use validated engine output only; minimise transmitted personal data; account for API costs, AI transparency and age-appropriate safeguards. |
| Profiles/comparisons | Username alone does not prove account ownership. Verify control; only compare explicitly released stats; support privacy revocation and deletion. |
| Leaderboards | Metric definitions and sample sizes need validation; five games may be too few. Keep platform/time-control groups separate; decide rating snapshot and Daily activity rules. |
| Infrastructure | No production backend/database/auth/persistence verified. Figma Make is the chosen platform; verify the concrete backend/deployment setup, GitHub workflow, data region, privacy, exportability and costs. |
| Budget | No reliable total until stack, model, traffic and analysis volume are known. Example Vercel Pro + Supabase Pro: about $45/month before overages/tax; not an approved stack. |
| Privacy/compliance | Usernames, games, ratings and profiles can be personal data. Prepare GDPR controls, contracts, retention/deletion, security, imprint and consent requirements. |
| Minor owner | Provider contracts/business steps need guardian/legal review; do not independently enter paid contracts or begin business operation without required approvals. |
| Licensing/brand | Stockfish GPLv3, chess.js BSD-2-Clause; preserve notices and verify distribution obligations. Complete DPMA/EUIPO/WIPO similarity search for Chesslytics and feature names. |

## 4. GitHub/Notion preflight and discrepancies
- GitHub repo: `teamchesslytics/chesslytics`; default branch `main`.
- Verified `main` head at review: `0a6709a8481645bfae34fbc38790cccce46d6310`.
- Open PR search returned no open PRs.
- Branch search found `research/ch-001-002-import-apis`, but did not find `feature/game-analysis-import`. Broad branch search returned a pagination cursor, so it was not a complete branch inventory. Verify exact branches before work.
- GitHub Task Board and Notion AI Team confirm three separate Claude assignments. Live Claude sessions were not independently verified; status is based on explicit owner confirmation.
- **CH-013 prompt conflict:** the current GitHub prompt contains older Lichess-first / Chess.com-blocked language. This conflicts with newer Task Board and DEC-002: Chess.com and Lichess are equal product priorities; retain Chess.com development/internal-test integration; public release is separately permission-gated. The newer owner-confirmed decision takes precedence. Claude should document the stale prompt conflict and not treat it as current policy.
- This document does not dispatch Claude, prove work has started, approve merges, or decide unresolved backend/database details. Figma Make itself is the user's confirmed platform choice.

## 5. Source documents
- Notion feasibility review: https://app.notion.com/p/446933524b298145bd99c820a30c50bc
- Notion Task Board: https://app.notion.com/p/444933524b2981ebb7c0eec3f350e79d
- Notion AI Team: https://app.notion.com/p/444933524b2981bab8a0f1c1d6e80808
- GitHub Task Board: https://github.com/teamchesslytics/chesslytics/blob/main/AI_TEAM/TASK_BOARD.md
- GitHub Decisions: https://github.com/teamchesslytics/chesslytics/blob/main/AI_TEAM/DECISIONS.md
