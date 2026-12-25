> [!WARNING]
> **Development has stopped.** This fork is no longer maintained. Use the original project instead.

# Agent Deck — Sage-Cat fork

## Original project

- Repository: [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)
- Base commit: [`5a8048b79604`](https://github.com/asheshgoplani/agent-deck/commit/5a8048b796044f96e6486fec312d73954a0c2b8f) (2026-12-06, v1.16.43 + 10 commits)

## Changes compared to the original

- **Multi-agent workflows.** A new `agent-deck workflow` command and `internal/workflow` package. A lead agent runs a task through built-in workflows: code (implementation, verification, review and a local commit), review, publication writing, research and refactoring. A workflow can be paused, resumed, cancelled, retried, reassigned and exported, and its final report can be passed to a local command.
- **Workflows in the TUI.** A Workflows panel (`Alt+F`) with a catalog and a list of runs, forms for starting a workflow, and markers for workflow sessions. Sessions waiting for the user are marked with `!`.
- **Session launch.** Exact resume of a native conversation, `--read-only` sessions confined to their directory and permission profile without inherited API keys, `--no-parent-dir`, and removal of sub-sessions together with their parent.
- **Fixes.** Attaching from inside tmux and detecting a working Codex session.
- **No CI.** The original's CI and bot configuration is removed, and GitHub Actions is disabled.
- **Size.** Without the CI removal, 259 files changed, about 57,000 lines added, mostly in `internal/workflow`, `internal/ui`, `internal/session` and `cmd/agent-deck`.

## Where to find the changes

- Branch `main`: all changes, 352 commits from 2026-11-26 to 2026-12-12.
- [Comparison with the base commit](https://github.com/Sage-Cat/agent-deck-complex/compare/5a8048b796044f96e6486fec312d73954a0c2b8f...main)
