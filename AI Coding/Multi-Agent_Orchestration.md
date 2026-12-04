# Multi-Agent Orchestration

## Interview terms

- **Subagent** — An agent delegated a bounded task, typically with its own context, that reports a result to its caller.
- **Agent team** — Multiple agents working on a common goal with a coordination mechanism, such as shared task state or messages.
- **Orchestration** — Assigning tasks, managing dependencies, collecting results, and verifying the combined change.

## Subagent vs skill in Claude Code

| Aspect | Skill | Subagent |
|---|---|---|
| What it provides | A reusable procedure and optional supporting files | A delegated worker with its own instructions and tool configuration |
| Context | Runs in the caller's conversation by default | Typically starts with a separate context, its own instructions, and the delegated task. Its report returns to the caller. |
| Invocation | The user can run `/skill-name`. The model can also select an eligible skill. | The model can delegate through the Agent tool. The user can request a named subagent or select one with an `@` mention. |

Claude Code can run a skill in a separate subagent context with `context: fork`. Context separation concerns conversation history. File access depends on the worker's tools, permissions, and workspace.

**When to use each** — Use a skill to standardise how a migration gets reviewed. Use a subagent to inspect a large migration independently and return a brief report. A subagent can also apply a skill.

## Example subagent definition

Save a shared agent in `.claude/agents/migration-reviewer.md` or a personal agent in `~/.claude/agents/migration-reviewer.md`.

```markdown
---
name: migration-reviewer
description: Review schema changes for rollout and rollback risks.
tools: Read, Grep, Glob
---

Inspect the assigned migration and affected callers.
Report findings with file references and label any unverified assumptions.
```

Example handoff: “Use the migration-reviewer subagent to inspect `db/migrations/004_add_status.sql`. Return rollout risks and the files that support each finding.”

See [Claude Code subagents](https://code.claude.com/docs/en/sub-agents) and [forked skills](https://code.claude.com/docs/en/skills#run-skills-in-a-subagent).

## Coordination patterns

- Parallelise independent tasks such as investigating a failure and reviewing related tests. Sequence tasks that depend on an unsettled interface or edit the same files.
- Give each worker the goal, files it owns, shared contracts, expected output, and checks to run. Use a separate [worktree](Sandbox_Cloud_Execution.md#interview-terms) for concurrent writers when useful.
- Keep handoffs focused on findings, files changed, checks, and blockers. Have one owner resolve conflicts and run integration checks against the combined result.
- Reach for one agent when work is tightly coupled. Parallel work adds context, review, and integration overhead.
