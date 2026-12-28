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

Wix is a platform, not an AI agent. Direct Wix-related changes may use `[Wix]`; the watcher reports this as **PLATFORM (Wix)**.

### How the watcher decides

- Marker at the start of the commit subject and exact match: report the corresponding agent.
- Missing, misspelled or misplaced marker: report **UNVERIFIED**.
- The watcher never guesses the AI from the GitHub account or commit author.
- Markers are self-reported metadata, not cryptographic proof of tool identity.

The watcher is read-only: it does not edit, approve, merge or revert changes.


## Agent Mention Router

`agent-mention-router.yml` listens for newly created comments in Issues and Pull Requests. It routes the first explicit supported mention to that provider's API and posts the answer as a new comment.

| Mention | Provider | Required repository secret |
|---|---|---|
| `@Claude` | Anthropic | `ANTHROPIC_API_KEY` |
| `@ChatGPT` | OpenAI | `OPENAI_API_KEY` |
| `@DeepSeek` | DeepSeek | `DEEPSEEK_API_KEY` |
| `@Perplexity` | Perplexity | `PERPLEXITY_API_KEY` |

Add keys under **Settings → Secrets and variables → Actions → New repository secret**. Never commit API keys to files. Optional model overrides can be configured as Actions variables: `CLAUDE_MODEL`, `OPENAI_MODEL`, `DEEPSEEK_MODEL`, and `PERPLEXITY_MODEL`.

Only comments whose GitHub author association is OWNER, MEMBER, or COLLABORATOR can trigger provider calls; comments from public visitors are ignored. Bot comments are ignored to prevent loops. The workflow sends the issue/PR title, description, triggering comment, and selected Chesslytics context/rules to the chosen provider. It is comment-only: it does not edit files, commit code, or open pull requests.

**API billing is separate from ChatGPT/Claude website subscriptions.** A provider API key may incur usage charges. A missing key produces a setup note instead of an API call.

GitHub Copilot is handled through GitHub's native Copilot coding-agent support rather than this API router. To request code changes, mention `@copilot` in a pull request comment (when Copilot coding agent is enabled) or assign an Issue to Copilot. Wix is a platform, not a conversational AI agent.
