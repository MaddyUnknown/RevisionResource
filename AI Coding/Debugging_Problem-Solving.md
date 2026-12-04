# Debugging and Verification

## Debugging loop

1. Capture the expected and actual behaviour, reproduction steps, and first useful error.
2. Reproduce from a known baseline. Narrow the failure using a focused test, logs, or a last known good revision.
3. Form a hypothesis and check it against the code or runtime evidence before changing code.
4. Make the smallest fix that addresses the cause. Where practical, prove the regression test fails before the fix and passes after it.
5. Run the focused checks and relevant integration tests. Report checks that could not run and why.

## Prompt patterns

- **Reproduce before concluding** — “Reproduce the CSV failure with the smallest input. Show the command, expected result, and actual result. If you cannot reproduce it, report what you tried and identify the evidence still needed.”
- **Test before and after the fix** — “Add a focused test for quoted commas. Confirm it fails on the current code, then make the smallest fix. Run the same test again and report the result separately from any broader checks.”

## Interview terms

- **Regression test** — A check that fails if previously working behaviour breaks again.
- **Grounding** — Support a claim with evidence from source code, tool output, or authoritative docs. Verify guessed APIs against the installed version.
- **Evaluation (eval)** — A repeatable check of agent behaviour across representative tasks. Score outcomes such as correctness and adherence to constraints rather than prose quality alone.
- **Agent observability** — Use an execution trace to inspect tool calls, results, retries, and timing or token usage when recorded. An eval tells you whether the run passed. A trace helps explain why.
- **Golden task** — A fixed benchmark task with known success criteria. Pin the starting repository state and use the same verification checks across runs.
- **Eval rubric** — Explicit scoring criteria for each run. For a bug fix, check that the regression test passes, public behaviour stays compatible, and the diff stays in scope. Record time and cost alongside quality scores.

## Review gotchas

- **Owning an agent-written change** — Before approving it, explain what changed and why, trace the behaviour through the normal entry point, and confirm that existing caller contracts still hold wherever the task did not explicitly change them.
- Exercise the normal entry point, edge cases, and affected callers. For stateful changes, consider partial failure and retries.
- **Idempotency** means repeating the same operation has the same intended effect as running it once. After a write times out, check whether it already succeeded before retrying. When the API supports idempotency keys, reuse the same key for retries of the same request. For example, retry issue creation with the original key to avoid a duplicate.
- Inspect assertions for weakened expectations, excessive mocking, and tests that merely repeat implementation logic.
- Read the diff for unrelated edits, silent error handling, unexpected dependencies, and changes to data or API contracts. A passing suite only covers what its assertions exercise.

Related: [AI Coding Workflow](AI_Coding_Workflow.md) · [Claude Code checkpointing](Claude_Code_CLI.md)
