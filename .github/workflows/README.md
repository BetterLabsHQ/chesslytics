# GitHub Actions Workflows

## Agent Change Watcher

`agent-change-watcher.yml` runs automatically on pushes to branches and when pull requests are opened or updated.

The report appears in the workflow run's **Summary** and records:
- GitHub account that triggered the event.
- Commit author and commit message.
- Files added, modified or removed (including change counts on pull requests).
- Direct pushes to `main`, flagged for review.

### Agent attribution

Use an agent marker at the beginning of every commit subject, for example:
- `[Claude] Implement Lichess importer`
- `[Copilot] Add importer tests`
- `[DeepSeek] Review Stockfish integration`
- `[ChatGPT] Update project documentation`

Without a marker, the watcher reports the agent as **UNVERIFIED**. GitHub records the account and commit metadata, not which AI tool was used behind a shared account.

The watcher is read-only: it does not edit, approve, merge or revert changes.
