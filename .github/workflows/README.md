# GitHub Actions Workflows

## Agent Change Watcher

`agent-change-watcher.yml` runs automatically on pushes to branches and when pull requests are opened or updated.

The report appears in the workflow run's **Summary** and records:
- GitHub account that triggered the event.
- Agent/platform attribution for each commit.
- Commit author, subject and SHA.
- Files added, modified or removed (including change counts on pull requests).
- Direct pushes to `main`, flagged for review.

### Mandatory AI markers

Every AI agent must put its exact marker at the **very beginning of the first line (commit subject)** of every commit:

| AI agent | Required marker |
|---|---|
| ChatGPT | `[ChatGPT]` |
| Claude | `[Claude]` |
| GitHub Copilot | `[GitHub Copilot]` |
| Perplexity | `[Perplexity]` |
| DeepSeek | `[DeepSeek]` |

Examples:
- `[Claude] Implement Lichess importer`
- `[GitHub Copilot] Add importer tests`
- `[DeepSeek] Review Stockfish integration`
- `[Perplexity] Verify Lichess API limits`
- `[ChatGPT] Update project documentation`

Each commit must have exactly one marker. If different agents contribute, create separate commits so attribution stays clear. The agent that actually made the change is responsible for its marker.

Only the five AI-agent markers listed above are valid. Platform names are not attribution markers. Wix is excluded from the Chesslytics project and must not be used.

### How the watcher decides

- Marker at the start of the commit subject and exact match: report the corresponding agent.
- Missing, misspelled or misplaced marker: report **UNVERIFIED**.
- The watcher never guesses the AI from the GitHub account or commit author.
- Markers are self-reported metadata, not cryptographic proof of tool identity.

The watcher is read-only: it does not edit, approve, merge or revert changes.


## Agent Mention Router — DISABLED

**Status: DISABLED / DO NOT USE.** The mention router is retained in the repository for reference, but it is technically inactive. It must not be used, manually re-enabled, or relied on to process GitHub comments. New Issue or Pull Request comments do not trigger provider API calls or automatic replies.

Reactivation requires explicit approval from the Chesslytics project owner. Until then, handle agent requests manually through the relevant AI interfaces. Native GitHub Copilot features, where available, are separate from this router.
