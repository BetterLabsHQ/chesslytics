# Comparative Import Platform Audit – Lichess and Chess.com

**Recorded:** 2026-12-28  
**Status:** Research finding supplied for project review; not a legal opinion or a completed implementation audit.  
**Decision:** Lichess and Chess.com are equal product priorities. Production release order is gate-driven.

## Executive summary

The supplied comparative audit concludes that both public-game import paths are technically feasible. It identifies permission clarity and API shape—not basic technical feasibility—as the principal differences.

- **Lichess:** Public game export is described as available without user authentication through a streamed PGN/NDJSON endpoint with useful filters. The audit describes commercial-use terms as clearer, subject to API rules, rate limits, and licences.
- **Chess.com:** Public PubAPI access is described as technically straightforward but archive-oriented: fetch an archive index, then monthly archives. The audit flags potentially conflicting statements between PubAPI guidance and the User Agreement / Developer Agreement regarding automated and AI-related access. Written clarification/authorisation is therefore a production gate for the intended commercial analysis use.
- **Important distinction:** Both platforms are equal product targets. A platform that clears its production gates earlier may be enabled first; this does not create a standing product-priority preference.

All endpoint details, rate-limit figures, freshness statements, and legal interpretations must be rechecked against current official sources before implementation or production use. This document records the supplied audit and is not legal advice. Chess.com permission has not been confirmed.

## Platform comparison

| Dimension | Lichess | Chess.com |
|---|---|---|
| Public game access | Anonymous public export described | Anonymous read-only PubAPI described |
| Export model | Streamed PGN/NDJSON with filters | Archive index plus monthly archives |
| Useful data | PGN, optional clocks/evals/accuracy/opening annotations when available | PGN, ratings/results/time control/ECO and accuracy when previously calculated |
| Request policy | Serial requests; respect documented throughput and 429 backoff | Prefer serial requests; parallel bursts may trigger 429 or blocking |
| Freshness | Export described as relatively current | Cache-based; stale archive responses are possible |
| Permission status | Audit describes commercial-use position as clearer | Written clarification needed for intended commercial engine/AI analysis if terms remain ambiguous |
| Main engineering concern | Streaming, checkpointing, serial scheduling, User-Agent | Monthly pagination, caching, serial scheduling, stale data and schema drift |

## Shared target architecture

```
Username + selected platform
          |
   Platform source adapters
   |                    |
 Lichess             Chess.com
 streamed export     archive index + monthly archives
   |                    |
   +------ raw payload store ------+
                    |
          PGN parser / normaliser
                    |
        canonical game model + dedup
                    |
          shared analysis queue
                    |
       versioned Stockfish workers
                    |
         common analysis results
                    |
                UI/API
```

Adapters should fetch and normalise platform-specific data only. Everything after canonicalisation should be platform-neutral.

## Canonical game model

Minimum fields to consider:

- Source identity: `platform`, `platform_game_id`, `game_url`
- Players: IDs/usernames, colours, ratings, results
- Game metadata: rated flag, variant, raw time control, time class, UTC timestamps
- Moves: raw PGN, initial/final FEN, parsed SAN/UCI moves, move clocks
- Opening: ECO, name, URL where available
- Platform analysis: explicitly namespaced `platform_*` accuracy/evaluation/annotation fields
- Provenance: `fetched_at`, source endpoint, cache age, raw payload hash, schema version

Preserve raw source payloads separately. Use the platform game ID for deterministic deduplication where available. Keep platform-provided analysis separate from Chesslytics' own versioned Stockfish metrics.

## Shared engineering requirements

1. Develop both adapters against the same interface and contract tests.
2. Bound imports and make them resumable with per-platform checkpoints.
3. Apply per-platform concurrency, User-Agent, rate-limit, retry, and cache policies.
4. Handle 429, network failures, missing archives, incomplete records, stale caches, and schema drift explicitly.
5. Keep Stockfish analysis platform-neutral and version the engine/configuration used.
6. Test standard games, large histories, missing platform metrics, incomplete metadata, and failure cases with fixtures.

## Chess.com permission workstream

Obtain written clarification/authorisation before production enablement if current terms remain ambiguous. The request should ask whether the planned commercial app may:

- Import public games through PubAPI for user-requested engine analysis.
- Store source games and derived per-user analysis.
- Process bulk archives or cross-user datasets, and whether those uses need separate permission.
- Use OAuth for identity/private-data access and what approval process applies.
- Display Chess.com accuracy, opening metadata, and move classifications under the applicable branding/IP restrictions.

Do not infer that OAuth resolves automated-access restrictions. Do not treat permission as granted until Chess.com confirms the intended use in writing. Do not use Chess.com data for model training or cross-user dataset construction without explicit permission.

## Production gates

- **Lichess:** Current terms and API documentation checked; compliant User-Agent; serial request scheduler; 429 backoff; streaming/checkpoint tests; privacy and end-to-end checks passed.
- **Chess.com:** Written permission/clarification for intended use; current API/terms checked; monthly archive and cache behavior tested; serial scheduler; stale-data and schema-drift handling; privacy and end-to-end checks passed.

Production enablement order follows which platform passes its gates first. Neither platform is deprioritised in product scope or engineering effort.

## Task-ID note

The current repository task board assigns CH-014 to the independent prototype review. The platform-comparison audit was also referred to as CH-014 in recent project discussion. Do not overwrite or merge those task identities silently; reconcile the task ID before changing task status or ownership.
