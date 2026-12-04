# Agent Skills

- **Skill** — Reusable instructions for a task or workflow, optionally bundled with examples, references, or scripts.
- Use a skill to capture a repeatable procedure, such as checking a migration against project conventions.
- In Claude Code, place a repository skill at `.claude/skills/<name>/SKILL.md`. Use the skill's name and description to help it match requests. Put essential instructions in the main file and link optional details from there.
- Claude Code supports invoking skills by name, such as `/review-migration`, and can select eligible skills automatically.
- Check whether the skill triggers on relevant requests, stays out of unrelated tasks, and produces the intended result. Review bundled scripts before running them.

## Example `SKILL.md`

File location: `.claude/skills/review-migration/SKILL.md`

```markdown
---
name: review-migration
description: Review database migration diffs for data loss, compatibility, and rollback risks.
---

# Review a migration

1. Read the migration and the code that uses the affected schema.
2. Check data loss, compatibility during rollout, and the rollback path.
3. Report findings with file and line references. Leave files untouched.
```

- **YAML front matter** stores metadata such as the name and when to use the skill.
- **Markdown body** stores the procedure, constraints, and expected output.
- **Optional supporting files** live beside `SKILL.md`. For example, link to `references/migration-checklist.md` for detailed checks and keep reusable validation scripts in `scripts/`.

Skills normally run in the caller's conversation. See [subagent vs skill](Multi-Agent_Orchestration.md#subagent-vs-skill-in-claude-code) for invocation, context sharing, and the `context: fork` option.

Related: [Progressive disclosure](Context_Engineering.md#interview-terms) · [Claude Code skills](https://code.claude.com/docs/en/skills)
