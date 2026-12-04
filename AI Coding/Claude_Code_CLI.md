# Claude Code CLI

## Commands

| Command | Use |
|---|---|
| `claude` | Start an interactive session. |
| `claude --continue` | Continue the latest session in the current directory. |
| `claude --resume` | Select a previous session to resume. |
| `/rewind` | Open the rewind menu for tracked edits and conversation. |

## Sessions, checkpoints, and Git

- **Session** — Conversation and working history that you can resume.
- **Checkpoint** — Claude Code's restore point for tracked file edits. Shell edits and external actions can fall outside its coverage.
- **Git commit** — Repository history you can inspect, share, and revert with Git. Use it for durable change history.

See [CLI reference](https://code.claude.com/docs/en/cli-reference) and [Checkpointing](https://code.claude.com/docs/en/checkpointing).

## Hooks and code navigation

- **Hook** — An action configured to run at a lifecycle event. Examples include checking a tool call before it runs or formatting an edited file after it runs. Available events and actions depend on the tool.
- **Language Server Protocol (LSP)** — A standard interface that exposes language-aware features such as diagnostics, go-to-definition, and reference lookup to clients.

See [Hooks reference](https://code.claude.com/docs/en/hooks) and [Claude Code code intelligence](https://code.claude.com/docs/en/plugins/code-intelligence).

Related: [Permissions](Permission_Safety.md) · [Skills](Skills.md) · [Plugins](Plugins.md) · [Subagents](Multi-Agent_Orchestration.md)
