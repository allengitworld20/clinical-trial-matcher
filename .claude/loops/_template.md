# Loop template

Copy this into a prompt when handing Claude a task to run as a loop. Fill in every line.
After the run, add a short entry to the "Loop log" table in docs/ai-workflow.md.

```
Task: <one sentence: what to build or fix>

Goal: <a command and the result that means done, e.g. `uv run pytest -q tests/ingest` exits 0>
The check is the only signal that counts. Don't judge your own work.

Invariants:
- do not edit <protected paths, e.g. tests/, evals/golden/, evals/profiles/>
- do not add skip/xfail markers, weaken assertions, or lower thresholds
- stay inside <files or folders this task may touch>
- if a test or label looks wrong, stop and say so instead of changing it

Stop when: goal met | <N> iterations | same failure 3 times in a row
If you stop without success: report the last failure and what you ruled out.

After: summarize the diff and explain every connection to existing code.
```

## Example: extraction prompt tuning (planned for Sat Jan 3)

```
Task: improve the extraction prompt in src/trial_matcher/extract/.

Goal: `uv run python -m evals.extraction --split dev` reports macro F1 >= <baseline + 0.05>.
The eval output is the only signal that counts.

Invariants:
- do not edit evals/golden/ or the eval harness
- never look at or tune against the test split; only the dev split
- change only the prompt and the Pydantic schema's field descriptions

Stop when: goal met | 8 iterations | F1 doesn't improve for 3 iterations in a row
If you stop without success: report per-field F1 and the failure patterns you saw.
```
