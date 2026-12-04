# Ralph Loops

- **Ralph loop** — A coding workflow that repeatedly invokes or continues an agent against a task, checks progress, and feeds the next iteration. Implementations vary. Some start fresh sessions and carry state in files or commits.
- The label describes the iteration pattern. **Zero-shot** describes prompting with zero examples. **Permission bypass** describes approval behaviour.

## A bounded loop

1. Give the agent a small task with machine-checkable acceptance criteria.
2. Run one iteration and preserve the diff, test results, and next action.
3. Stop on verified success, a repeated failure, a blocked dependency, or an iteration, time, or cost limit.
4. Review the final diff and evidence before integrating.

Example: finish when the CSV parser handles quoted commas and the parser suite passes. Stop after three attempts or when two iterations produce the same failure.

Related: [Debugging and verification](Debugging_Problem-Solving.md) · [Permissions](Permission_Safety.md)
