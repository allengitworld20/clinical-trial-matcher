# Clinical Trial Matcher: rules for Claude

DRAFT (Dec 22): Allen reviews and edits this file before the first feature.

## What this is
A patient enters a de-identified profile. The matcher returns recruiting trials from
ClinicalTrials.gov, ranked by fit. Each criterion is marked met, not met or unknown, and
quoted from the trial's own text. It gives information only and never medical advice.
Full plan: docs/reference/winter-break-plan.pdf. Loop workflow: docs/ai-workflow.md.

## Who writes what
- Claude writes the code. Allen reviews every change and has to be able to explain it.
- Nothing merges until Allen can explain the diff in his own words.
- After any change, explain every connection: what calls the new code, what it calls,
  what data goes in and out, and which existing file it touches.
- Keep each diff small enough to review in one sitting (aim for under ~300 lines).
- Don't add a dependency or service without asking first.
- Free only: no paid APIs, cloud resources or services. If something might cost money,
  stop and ask.

## Progress log
At the start of a session, read `docs/progress.md`. Before a session ends, update it:
what got done, any decisions made, and what's next. Keep it short.

## Feature workflow
1. Ticket on the GitHub Projects board, with a risk tier (low, medium or high).
2. Branch: `feat/<ticket#>-<short-name>` (in its own worktree from Week 2).
3. Plan mode first. Save the agreed plan to `docs/plans/<ticket#>-<short-name>.md`.
4. Build, as a loop when the task has a check that can be run (see below).
5. Review at the ticket's risk tier, then a tutor session, then merge.

## Loops
When a task is handed over as a loop, follow `.claude/loops/_template.md`:
- The stated check (exit code or eval score) is the only signal that counts. Don't
  judge your own work.
- Never edit tests, golden labels, eval profiles or eval thresholds to make a check pass.
  If one looks wrong, stop and say so.
- Respect the stop conditions. If you stop without success, report the last failure and
  what you ruled out.

## Risk tiers for this project
- Low: docs, comments, log lines, test-only changes. Read the summary, glance at the diff.
- Medium: ingestion, extraction prompts, search, matcher logic, API endpoints, frontend.
  Prove it works end to end with real output, then skim every line.
- High: anything that changes the judge (eval harness, golden labels, thresholds),
  guardrails and refusal logic, what personal data gets stored, secrets, and database
  migrations. Read every line slowly.

## Domain and safety rules
- Only synthetic or de-identified profiles. Never store names or dates of birth.
- Every match explanation must quote the trial's criteria text. No made-up criteria.
- The API and the UI must show the informational-only disclaimer and refuse
  medical-advice questions.

## Bug drills
Planted bugs live in `.claude/drills/`, which git ignores. Never reveal a drill's answer
unless Allen asks for it.

## Commands
- Install / sync dependencies: `uv sync`
- Tests: `uv run pytest`
- Lint: `uv run ruff check .` (add `--fix` to auto-fix)
- Format: `uv run ruff format .`
- Type check: `uv run mypy src`
- Add a dependency (ask first): `uv add <pkg>`, or `uv add --dev <pkg>` for dev tools
- Pre-commit hook (once per clone): `uv run pre-commit install`
