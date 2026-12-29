# Consolidated Game-Analysis Audit – Copilot, DeepSeek and Research

**Status:** Consolidated static review; no implementation decisions approved and no application code changed.  
**Date:** 2026-12-28  
**Inputs:** User-supplied Copilot audit; prior DeepSeek prototype review; Perplexity engine research report; current `docs/GAME_ANALYSIS_SPECIFICATION.md`; current repository and Notion project context.

## 1. Executive conclusion

The three reviews broadly agree that the browser prototype is a useful starting point but is not production-ready. The strongest shared concerns are API resilience and architecture, engine result/error handling, incomplete validation of chess terminal states, and unapproved classification/accuracy logic.

This consolidation is a findings register, not an implementation approval. All runtime-sensitive items remain unverified because no browser, server, live API, Stockfish runtime, or automated test harness was available in the evidence supplied.

## 2. Source-of-truth check and corrections

GitHub `main` is authoritative for code. Notion records project decisions and status.

- **Copilot's claim that `docs/GAME_ANALYSIS_SPECIFICATION.md` does not exist is incorrect.** The file exists on `main` with blob SHA `8547a1abd061b303e6f77df0661577b25ff38a18`. PR #13 was merged on 2026-12-28. Its status remains preliminary draft, not an approved implementation contract.
- The six prototype assets are present under `features/game-analysis/prototype/` on `main`. Copilot correctly identifies them as present. The feature README still incorrectly says four assets are missing.
- The current repository branch search returned `main` and documentation/research branches, but no `feature/game-analysis-import` branch. The handover and Notion task board still refer to that branch. Treat the branch reference as stale/unverified, not proof that the files are absent.
- Notion Task Board still describes CH-013 as interrupted and CH-014 as an outstanding DeepSeek review. The supplied Copilot audit and DeepSeek report now exist, so the task board is stale. Do not silently mark CH-013 complete: no completed Claude report was supplied.
- Current project decisions explicitly require equal priority for Lichess and Chess.com. The feature README, `docs/PRODUCT.md`, and `AI_TEAM/AGENT_TEAM.md` retain Lichess-first language and must be reconciled.
- Chess.com development/internal testing is allowed by the project decision; public production enablement remains gated pending current terms review and written clarification if ambiguity remains. Do not remove the integration from development solely because the site is unreleased.

## 3. Consolidated findings

### F-01 — Missing/invalid engine score can be accepted as 0 cp
**Severity:** High  
**Type:** Confirmed static defect; runtime path requires a test.

The prototype initializes an analysis result with `{t:'cp',v:0}`. If Stockfish returns bestmove without a valid score, the caller can treat the default as a valid evaluation and derive a misleading 50% Win% value. This is independently identified by DeepSeek and documented in specification v0.1.

**Required action:** Replace the default with an explicit incomplete/error state. Accept only a parsed, valid score; preserve bound flags and distinguish mate from cp. Add tests for missing score, `bestmove (none)`, timeout, and engine failure.

### F-02 — Browser-side platform API adapters conflict with the intended production boundary
**Severity:** High  
**Type:** Confirmed architecture mismatch; not proof that the prototype cannot fetch data.

Both platform adapters call external APIs directly from the browser. Project decision DEC-004 and the architecture docs specify a server-side import proxy/boundary. This exposes usernames and retrieved game data to browser-side requests and leaves retry, caching, rate limits, and canonicalization in UI code.

**Required action:** Keep the prototype as a prototype. Design separate Lichess and Chess.com server adapters feeding one canonical game schema and shared analysis pipeline. Preserve platform-specific API behavior and permission gates. Do not implement a server architecture until the hosting/runtime choice is confirmed.

### F-03 — API requests lack deadlines, cancellation, and robust error classification
**Severity:** High  
**Type:** Confirmed static gap; user-visible hang behavior requires runtime testing.

The shared fetch helper does not use AbortController or a deadline. It collapses most non-404 failures into a generic message. A stalled request can leave the import flow busy. HTTP 429, Retry-After, 5xx, malformed payloads, and partial results are not handled distinctly.

**Required action:** Define bounded request and total-import deadlines; implement abort/cancellation, explicit status mapping, Retry-After handling, bounded backoff, and partial-result reporting. Test mocked 200/404/429/5xx/network timeout/truncated responses.

### F-04 — Import history is bounded and not resumable
**Severity:** High for the intended product; prototype limitation rather than a standalone bug.

Lichess is capped at ten games. Chess.com reads at most the latest three monthly archives and stops after ten games. There is no cursor/checkpoint/resume state or source-platform/game-ID deduplication.

**Required action:** Define incremental import and checkpoint contracts for both platforms. Preserve equal functional scope and quality. Test multi-month histories, interrupted streams, stale caches, duplicates, and resume behavior.

### F-05 — UCI lifecycle and worker cancellation need a managed session
**Severity:** High  
**Type:** Static lifecycle risk; concurrency and timeout behavior require runtime tests.

The prototype replaces global `onmessage`/`onerror` handlers for each command. Timeouts reject the promise but do not send UCI stop/quit in the request helper; worker termination occurs in some outer error paths. There is no user cancellation or request-generation guard.

**Required action:** Introduce a single-owner engine session/queue with explicit startup handshake, request lifecycle, timeout, cancellation, cleanup, and worker replacement. Test delayed/stale messages, timeout, cancellation, and restart. Do not add concurrent engine commands without a defined protocol.

### F-06 — UCI initialization sequence needs verification
**Severity:** Medium–High  
**Type:** Runtime-sensitive.

The code sends `uci` and `isready` together and waits for `readyok`, rather than explicitly waiting for `uciok` before `isready`. Specification v0.1 already records this as a runtime check.

**Required action:** Implement/verify the documented UCI handshake sequence and add a worker protocol test.

### F-07 — Terminal positions and draw handling are incomplete
**Severity:** High  
**Type:** Static logic concern; exact behavior needs reference tests.

The code only attaches a draw marker to the final position under a combined `isDraw()` and PGN-result condition. The rules layer must explicitly cover checkmate, stalemate, insufficient material, repetition, and move-count draws. A PGN result header is not a substitute for position-level state.

**Important correction to Copilot:** The UCI position command includes the initial FEN plus the preceding move history. That is a positive design element and is relevant to repetition detection. It is not accurate to say the command contains only an isolated FEN. However, the application-level draw logic still needs full validation.

**Required action:** Build curated tests for checkmate, mate-in-N, stalemate, insufficient material, threefold repetition, 50-move/fifty-move conditions, and agreement draw. Confirm chess.js history semantics and UCI replay behavior with the bundled Stockfish 18 Lite engine.

### F-08 — Classification and accuracy are hard-coded and not approved
**Severity:** High  
**Type:** Confirmed static implementation fact; correctness is a product/model decision.

The prototype contains fixed Win% drop thresholds and a fixed per-move accuracy formula with arithmetic-mean game aggregation. DeepSeek and Copilot both identify this. Specification v0.1 describes the formulas but explicitly does not approve them.

**Required action:** Do not merely move constants into configuration and call the issue solved. Decide and version the evaluation method, units, thresholds, boundary rules, mate/forced-move handling, accuracy aggregation, calibration set, and model limitations. Compare Method A and Method B on the same benchmark positions before selecting one. Do not claim equivalence to Lichess accuracy or Chess.com CAPS2.

### F-09 — Import payload validation is insufficient
**Severity:** Medium  
**Type:** Confirmed static gap; malformed-response behavior requires tests.

Chess.com response objects and Lichess NDJSON lines are assumed to have required fields. One malformed NDJSON line can abort the entire import; missing nested fields can trigger uncontrolled exceptions.

**Required action:** Validate schemas and required fields. Parse NDJSON line-by-line and report partial results explicitly. Normalize timestamps and validate PGN before passing games to the analysis layer.

### F-10 — Best-move parsing and explanation path lack defensive validation
**Severity:** Medium  
**Type:** Potential defect; runtime test required.

Explanation logic assumes the engine's best move exists, is syntactically valid, and is legal in the relevant position. Empty/none/malformed bestmove responses can throw during SAN conversion.

**Required action:** Validate UCI move syntax and legality before constructing SAN. Represent no-best-move terminal states explicitly and omit move-specific explanations when no valid move exists.

### F-11 — Worker/WASM deployment assumptions need verification
**Severity:** Medium  
**Type:** Runtime/deployment-sensitive.

The prototype uses relative worker/WASM paths and a HEAD preflight requiring `application/wasm`. Copilot also notes the JS loader's default WASM filename; DeepSeek flagged the HEAD/MIME assumption. The actual loader path behavior and server configuration were not tested.

**Required action:** Verify the bundled loader's actual `locateFile`/URL resolution. Test the prototype from an HTTP server, nested path, and production-like CDN. Avoid rejecting a valid GET solely because HEAD is unsupported or the MIME type differs; configure correct WASM MIME where supported.

### F-12 — Browser/mobile accessibility and layout need a real device pass
**Severity:** Medium  
**Type:** Static accessibility concern plus runtime visual test.

The page has a 460px maximum width, uses container query units, and renders the board as text pieces in divs. Keyboard and screen-reader semantics are incomplete.

**Required action:** Test supported iOS Safari and Android Chromium versions, narrow widths, keyboard navigation, accessible square labels, and move summaries. This is a pre-integration quality item, not the first engine-correctness blocker.

### F-13 — Licensing and attribution require distribution review
**Severity:** Medium  
**Type:** Legal/compliance review, not a confirmed violation.

Stockfish GPL notices and chess.js license text are present. Presence of notices alone does not establish that the final distribution, modifications, and corresponding-source obligations are satisfied. The Stockfish JS bundle contains a Chess.com copyright label that should be understood in provenance review.

**Required action:** Preserve all notices, establish exact source/version correspondence, and have the final distribution model reviewed before public release.

### F-14 — Chess.com public activation must remain gated
**Severity:** High for public release; not a reason to remove internal development support.

The prototype offers Chess.com as a selectable source and directly calls PubAPI. The project decision allows internal development/testing but does not confirm permission for the planned public commercial engine/AI analysis.

**Required action:** Separate development and production configuration. Keep internal tests possible. Ensure public production cannot activate the connector until current terms and the written clarification/authorisation gate are resolved. No permission is assumed.

## 4. Documentation and project-state cleanup

1. Update `features/game-analysis/README.md`: six prototype assets are present under `prototype/`; remove stale missing-file claims, Lichess-first wording, and obsolete branch assumptions. Preserve the original ZIP checksums as original-source checksums; do not compare them as if they were hashes of the current GitHub files.
2. Update `docs/PRODUCT.md` and `AI_TEAM/AGENT_TEAM.md` to equal Lichess/Chess.com priority, consistent with the merged decision.
3. Clarify `AI_TEAM/PARTIEANALYSE_HANDOVER.md`: current asset location and branch reference. Search confirmed no `feature/game-analysis-import` branch in the returned branch list.
4. Reconcile the Notion Task Board and GitHub Task Board. CH-014 is assigned to DeepSeek prototype review in GitHub; platform comparison is separate. Do not reassign the ID without recording the resolution.
5. Correct Copilot's specification finding in any downstream report: specification v0.1 exists on main but remains preliminary and unapproved.

## 5. Agreed implementation sequence (recommendation, not approved decisions)

1. **Correctness guardrails:** missing-score handling, bestmove validation, UCI handshake, worker session lifecycle, terminal-state test fixtures.
2. **Analysis-model decisions:** benchmark Method A vs B; decide classifications, accuracy, missed opportunities, and engine budget. Update specification to an explicitly approved version only after project-owner decisions.
3. **Import reliability:** request deadlines, error taxonomy, 429/backoff, schema validation, partial imports, checkpoints and deduplication for both adapters.
4. **Architecture design:** server-side adapters, canonical schema, shared analysis queue/storage boundary. Keep Lichess and Chess.com equal.
5. **Integration and product readiness:** browser/mobile/accessibility, licensing, Chess.com permission gate, end-to-end testing.

Do not hand Claude an unbounded “fix everything” task. Each implementation task should specify files, acceptance tests, non-goals, and must be delivered on a separate branch with a reviewable PR.

## 6. Test status and limitations

**Tests actually performed by Copilot:** static file inventory, byte-count/SHA-256 checks, repository/worktree status, source searches, and documentation contradiction searches.

**Not performed:** browser or server runtime tests, live API tests, Stockfish execution, worker/WASM startup, E2E tests, mobile-device tests, or legal permission verification.

DeepSeek's review was also static in the supplied report; no browser, worker/WASM, or Stockfish runtime was executed. Perplexity's report is research, not a repository/runtime test.

## 7. Open decisions retained from specification v0.1

- Method A, Method B, or hybrid for move-loss evaluation.
- Classification scale, thresholds, and units.
- Accuracy formula and aggregation.
- Missed-opportunity criteria and benchmark.
- Fixed-depth, fixed-node, or adaptive engine budget.
- Targeted second-pass analysis.
- Exact production storage and execution architecture.

None is approved by this consolidation.

## 8. Current repository-state correction — 2026-12-30

This section updates current-state references in this 2026-12-28 snapshot. It does not rewrite the historical findings or imply that any runtime issue has been fixed.

- **Original ZIP archive:** GitHub commit `24f3da77930c6300eefcba753cac5d8bdb65f5f4` (`Delete codes/gamereview/chesslyt-analyse-gefixt.zip`, 2026-12-28 14:49:57 UTC) removed `codes/gamereview/chesslyt-analyse-gefixt.zip`. A current fetch of that path returns 404 on both `main` and `research/ch-001-002-import-apis`. The archive was not found in the connected conversation/Library file search. Its original contents cannot be re-audited from the current repository.
- **Current prototype assets:** all six files are present on `main` under `features/game-analysis/prototype/`: `index.html`, `chess.js`, `stockfish-18-lite-single.js`, `stockfish-18-lite-single.wasm`, `Copying.txt`, and `chess-js-LICENSE.txt`. Their presence does not establish browser/worker/WASM runtime success or production readiness. `codes/gamereview/prototype-source/` currently contains only a README.
- **Branch references:** a search on 2026-12-30 did not return `feature/game-analysis-import`; treat it as unverified and check before use, not as definitively absent. `research/ch-001-002-import-apis` exists, but comparison with current `main` shows it is divergent (2 commits ahead, 95 behind). It is not a current-main substitute.
- **Documentation state:** PR #21 merged the game-analysis README correction (merge commit `0b936e76e3da43dc0f884a25fa9e6d96bc9975a5`). PR #22 merged the GitHub Task Board synchronization (merge commit `b4ee757e7862cbe29ac461dcc7c0f5149026af26`). The statements in sections 2 and 4 above that described these items as pending are historical as of 2026-12-28 and are superseded by this update.
- **Product priority:** current confirmed project decisions require equal priority for Lichess and Chess.com. Historical Lichess-first recommendations in research material are not binding. Chess.com remains available for development/internal testing; public production activation is separately gated pending terms review and written clarification/authorization if ambiguity remains.

CH-013 must distinguish the unavailable original ZIP from the current files. Do not invent the archive's contents, claim it was re-inspected, or mark the audit complete without the evidence required by its task prompt.
