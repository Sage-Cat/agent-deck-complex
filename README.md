> [!WARNING]
> **Development has stopped.** This fork is no longer maintained. Use the original [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck) or the smaller fork [Sage-Cat/agent-deck-light](https://github.com/Sage-Cat/agent-deck-light).

# agent-deck-complex

agent-deck-complex is a fork of [Agent Deck](https://github.com/asheshgoplani/agent-deck), a terminal session manager for AI coding agents. It branched from upstream commit [`5a8048b79604`](https://github.com/asheshgoplani/agent-deck/commit/5a8048b796044f96e6486fec312d73954a0c2b8f) (2026-12-06, v1.16.43 plus 10 commits) and was developed from November 26 to December 12, 2026. The fork added multi-agent workflows that run inside Agent Deck sessions. With about 57,000 added lines in 259 files, it became too large to keep in step with upstream, so its development has stopped. [agent-deck-light](https://github.com/Sage-Cat/agent-deck-light) keeps a few session and interface fixes on a newer upstream release.

## Differences from the original

### Built-in workflows

`agent-deck workflow` runs one task through a fixed set of agents under a lead agent. The lead's session is the parent of the other sessions, and only the lead asks the user questions. The built-in kinds are:

- `code` implements a goal, runs the checks given with `--check`, sends the change to an independent review and ends with a local commit and its evidence.
- `review` and `review-deep` review a branch's change since its base, or any files, logs or artifacts that `--target` names.
- `refactoring` maps the code and freezes the acceptance criteria and tests. It then runs a baseline, at least three independent review cycles, a final audit and the full test suite on the integrated commit.
- `scientific-writing` writes or edits a paper, report or thesis chapter from research materials and checks the text by program.
- `research` answers a question with evidence outside Git. Its agents read remote sources only through listed commands.

A workflow can be paused, resumed, cancelled, retried, reassigned and exported as `report.json` and `report.md`. Its final report can also be passed to a local command. Role presets give each role a tool, account, model and reasoning effort.

### Terminal interface

- The Workflows panel (`alt+f`) shows the catalog of built-in workflows and the running workflows in separate tabs. It starts a workflow from a form and shows its steps and result.
- The session list marks workflow sessions. A session that waits for the user's action is marked with `!`.
- Deleting a parent session also deletes its sub-sessions. `agent-deck remove` does the same.

### Sessions

- `session start --expected-native-id` resumes only the bound Claude or Codex conversation and can also require its provider, account and group.
- `--read-only` starts Claude or Codex without a permission bypass, so the agent may write only in the session's directory. A read-only Codex session can be confined further by a permission profile. API keys inherited from the tmux server are dropped.
- `--no-parent-dir` links a child session to its parent without giving the child the parent's folder.
- `session stop --dead-only` marks a session stopped when its tmux session no longer exists.

### Fixes and repository

- Attaching from inside tmux works, and a working Codex session is detected.
- The original's CI and bot configuration is removed, and GitHub Actions is disabled.

## Where to find the changes

Branch `main` holds all 352 commits of the fork. See the [comparison with the base commit](https://github.com/Sage-Cat/agent-deck-complex/compare/5a8048b796044f96e6486fec312d73954a0c2b8f...main).

## Build

Building needs Go 1.26.11 or newer.

```sh
make build         # writes the binary to ./build/agent-deck
make install-user  # copies it to ~/.local/bin
```

The workflow commands are described in [docs/reference/cli.md](docs/reference/cli.md#agent-deck-workflow) and [skills/agent-deck/references/session-workflows.md](skills/agent-deck/references/session-workflows.md). The rest of the documentation describes upstream Agent Deck at the fork point.

## License

The fork keeps the upstream [MIT license](LICENSE).
