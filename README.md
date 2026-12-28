# Chesslytics

**Think Deeper. Play Better.**

Chesslytics is a chess game-analysis and improvement platform. Its goal is to help players understand their decisions through reliable, engine-backed analysis.

## Current release status

**The Chesslytics website has not been publicly launched yet.** The project is still in development. There is currently no confirmed public production URL.

- Preview, test, or temporary deployment URLs must not be treated as the official public website.
- An unavailable URL or a 404 response before launch does not by itself prove that the application code is broken.
- Do not describe the website as publicly available or released until the project owner explicitly confirms the launch.
- Before a release, verify the production deployment, domain configuration, and the actual application routes.

## Current priority
1. Prioritize the Lichess username-based import.
2. Prepare and internally test the Chess.com integration during development.
3. Normalize platform data into one internal game model.
4. Analyse positions and moves with Stockfish.
5. Apply the approved Chesslytics move classifications consistently.
6. Explain critical decisions and missed opportunities accurately.

Chess.com remains a planned platform and may be implemented and internally tested in the unreleased development environment. The fact that the website is not public yet is not blanket legal clearance: before enabling Chess.com for public users, check the then-current Chess.com terms and API requirements, including section 4.D of the User Agreement, and obtain written clarification if the intended use remains unclear.

## Product rules
- Users import games directly from Chess.com or Lichess by entering a username.
- **No user PGN upload, manual PGN import, or local file import.**
- PGN may be parsed internally if returned by a supported platform.
- Engine evaluations and variations must come from the chess engine; AI may explain but not invent them.
- Reliability and analysis quality take priority over feature expansion.

## Repository map
| Path | Purpose |
|---|---|
| `AI_TEAM/PROJECT_CONTEXT.md` | Shared project context |
| `AI_TEAM/TASK_BOARD.md` | Tasks and owners |
| `AI_TEAM/DECISIONS.md` | Approved product and architecture decisions |
| `AI_TEAM/RESEARCH.md` | Research and sources |
| `AI_TEAM/TEAM_RULES.md` | Binding collaboration rules |
| `AI_TEAM/ROLES/` | Team member role profiles |
| `AI_TEAM/PROMPTS/` | Task prompts and handovers |
| `AI_TEAM/REVIEWS/` | Audit and review reports |
| `AI_TEAM/DEVELOPMENT_LOG.md` | Confirmed development history |
| `docs/` | Product, architecture and API documentation |
| `codes/` | Prototype and application source, when present |

## Team
ChatGPT coordinates; Claude is the primary developer; GitHub Copilot supports coding and tests; Perplexity researches and verifies sources; DeepSeek performs independent reviews. Figma is the selected tool for interface design and UI prototypes. Wix/Velo is excluded from the Chesslytics project. The product will be built as a custom-coded web application. Vercel is a possible hosting option, but the final hosting architecture is not fixed.

## Current status
Use `AI_TEAM/TASK_BOARD.md` for actual task status. Documentation alone does not prove that a feature is implemented. The prototype ZIP referenced by earlier audit prompts was not found in the inspected `main` tree; its location or upload status still needs checking.

## Start here
Read `AI_TEAM/PROJECT_CONTEXT.md`, `AI_TEAM/TEAM_RULES.md`, `AI_TEAM/DECISIONS.md`, and `AI_TEAM/TASK_BOARD.md` before taking work. No framework, database or production host is final unless approved in `DECISIONS.md`.
