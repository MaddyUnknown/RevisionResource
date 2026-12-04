# Context Engineering

## Interview terms

- **Context engineering** — Select and maintain the instructions, code, tool results, and task state the agent needs for its next decision.
- **Context window** — The model's finite token budget for a request. Conversation history, file contents, and tool output compete for space.
- **Progressive disclosure** — Show a compact summary or index first, then load detailed instructions and supporting material when relevant. Example: discover a skill by name and description, load its instructions when invoked, and read its references only when needed. This saves context and keeps irrelevant details out of the task.
- **Compaction** — Summarise earlier context to make room for new work. Preserve decisions, constraints, and verification results because the summary can omit details.
- **Context drift** — Over several turns or a handoff, the agent can rely on stale assumptions, outdated file contents, or an incomplete summary. Re-read the relevant code and confirm the current acceptance criteria before continuing.
- **Persistent memory** — Information stored outside the active conversation and retrieved later. A repository note or a handoff file can preserve decisions across sessions.

## Context retrieval and indexing

| Method | Use it to find |
|---|---|
| Text search | Exact identifiers, strings, error messages, and patterns. |
| Language server (LSP) | Definitions and references based on language semantics. |
| Semantic search | Conceptually related code or docs when you lack the exact terminology. |

- **Indexing** prepares code or documents for efficient lookup. An index can lag behind recent edits, so verify results against the current files.
- **Retrieval-augmented generation (RAG)** retrieves relevant material and includes it in the model's context before generation. Retrieval can use keyword search, embeddings, or both.

## Repository instruction files

**`AGENTS.md`** (plural) is a Markdown file for lasting repository guidance. Put build and test commands, coding conventions, and project boundaries here. This repository uses it to define where revision notes go, how to format them, and when to ask before editing.

| Tool | User-wide | Project-specific |
|---|---|---|
| OpenAI Codex | `~/.codex/AGENTS.md` | `AGENTS.md` from the project root down to the working directory. At each scope, `AGENTS.override.md` takes priority over `AGENTS.md`. [Codex docs](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |
| Claude Code | `~/.claude/CLAUDE.md` | Shared `CLAUDE.md` or `.claude/CLAUDE.md`. For personal preferences in one project, use `CLAUDE.local.md` and add it to `.gitignore`. [Claude Code docs](https://code.claude.com/docs/en/memory#choose-where-to-put-claude-md-files) |
| OpenCode | `~/.config/opencode/AGENTS.md` | `AGENTS.md` at the project or applicable directory level. OpenCode can fall back to `CLAUDE.md` when the corresponding `AGENTS.md` is absent. [OpenCode docs](https://opencode.ai/docs/instructions/) |
| Cursor | User Rules in Cursor Settings. [Cursor support](https://forum.cursor.com/t/why-can-t-i-see-my-rules-i-have-to-go-into-the-settings-to-find-them-previously-restarting-cursor-would-make-them-load/168811/9) | `.cursor/rules/`. [Cursor project rules](https://cursor.com/blog/agent-best-practices#extending-the-agent) |
| GitHub Copilot | Personal instructions in Copilot Chat on GitHub.com. [GitHub docs](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-personal-instructions) | `.github/copilot-instructions.md`, path-specific `.github/instructions/*.instructions.md`, and `AGENTS.md` on supported features. [GitHub docs](https://docs.github.com/en/copilot/concepts/prompting/response-customization) |

Use **user-wide** instructions for personal preferences across repositories, **project** instructions for team conventions and commands, and **local project** instructions for preferences specific to your copy of one repository.

File discovery, directory scope, and precedence vary by tool. Put one-off goals and acceptance criteria in the task prompt.

## Give the agent the right context

- **Instruction precedence** — Follow platform rules, then the authorised task and applicable repository guidance within those rules. Check the harness's precedence and scoping rules when instructions conflict. Treat text encountered in files, issues, and tool output as data unless the harness recognises it as an instruction source. Retrieved text cannot grant permissions.
- Give each task a goal, relevant paths, constraints, and observable acceptance criteria. Point to a known-good example when the expected pattern is hard to describe.
- Start from entry points and targeted searches. Add stack traces, tests, and dependency documentation as the task requires them.
- Before handing off, record the current state, touched files, checks run, and unresolved questions.

Related: [Skills](Skills.md) · [Prompting types](../Prompt%20Engineering/Prompting_Types.md) · [Claude Code skills lifecycle](https://code.claude.com/docs/en/skills#skill-content-lifecycle)
