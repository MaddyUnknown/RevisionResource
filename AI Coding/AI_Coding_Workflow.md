# AI Coding Workflow

## Interview terms

- **Agentic coding** — A coding assistant works through a goal by choosing tools, observing their results, and deciding what to do next.
- **Agent loop** — The model proposes an action, receives the result, and decides whether to continue, ask for input, or finish.
- **Agent harness** — The runtime around the model. It assembles context, exposes tools, enforces permissions, executes tool calls, and returns results to the model. It can also manage session state and execution limits.
- **Human in the loop** — A person reviews decisions or results at defined points, such as accepting a design, approving an external action, or merging a change.
- **Spec-driven development** — Define observable behaviour and constraints before implementation, then use them to guide review and verification.

## Working loop

For a bug fix, the model might request a file read, then ask to run a failing test. The harness checks each request and returns the file or test output. The model uses those results to choose the next action and report how it verified the fix.

- **Plan first** when requirements are ambiguous, several components are affected, or rollback is costly. For a small, reversible fix with a clear test, inspect the code and proceed directly. A planning mode is read-only only when the harness enforces that boundary.

1. Define the outcome and success criteria. Clarify ambiguous behaviour before it becomes code.
2. Inspect the relevant entry point and existing conventions. For risky changes, agree on the plan and rollback path.
3. Implement a small, reviewable slice. Preserve caller contracts unless the task changes them.
4. Inspect the diff and run checks that exercise the changed behaviour.
5. Report changes, checks run, and remaining gaps before handing off or merging.

**Task prompt example** — “Accept quoted commas in CSV imports. Keep the public parser API unchanged. Add a focused regression test, run the parser suite, and report the results.”

- Model output varies across runs. Review the patch and test results as you would any other contribution.
- Use inline completion for local edits, discussion for exploring options, and an agent for scoped multi-step work.

Related: [Context Engineering](Context_Engineering.md) · [Debugging and verification](Debugging_Problem-Solving.md)
