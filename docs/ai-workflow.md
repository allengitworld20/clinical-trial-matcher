# How AI builds this project

This maps the six stages from "Building with AI" (docs/reference/building-with-ai.pdf)
onto the winter plan. Each stage starts in the week where the project first needs it,
so you learn one new mechanic at a time.

## Why this project suits loops
A loop needs a check a machine can run. This project has three, and they get stronger
over time:

1. **Tests** (`pytest`, `ruff`, `mypy`) from Week 1: did the code do what the plan said?
2. **Extraction eval** from Jan 2: precision and recall per field against the golden labels.
3. **Matching eval** from Jan 9: right trials, right met / not met / unknown per criterion.

The evals are the real "definition of done." Without them, a loop on prompt quality is
just Claude judging its own work.

## Stage by stage

| Stage | Starts | Where it shows up in this project |
|---|---|---|
| 1. Memory and skills | Mon Dec 22 | CLAUDE.md (project rules), CLAUDE.local.md (your private notes), first 5 agents |
| 2. Plan mode | Thu Dec 25 (ingestion) | Every ticket starts in plan mode. The plan is saved to `docs/plans/` and reviewed before any code |
| 3. Worktrees and subagents | Mon Dec 29 (Orca) | Workspace A builds the current ticket; workspace B runs test-writer, reviews or drills. Max two |
| 4. Loop engineering | Fri Dec 26 (small), Sat Jan 3 (real) | First loop: make incremental-update tests pass. Real loop: tune the extraction prompt against the dev split |
| 5. Graph engineering | Wed Jan 7 to Sat Jan 10 | Build graph: plan → build loop → test-writer loop → review loop. The product is a graph too: extract → match → explain → judge |
| 6. Risk-tiered review | Every merge, strict from Week 2 | Tier set on the ticket and PR template. High = anything that changes the judge, guardrails, PII, secrets |

## The loops planned so far

| When | Loop | Goal (the check) | Protected |
|---|---|---|---|
| Dec 26 | incremental updates | `pytest tests/ingest` exits 0 | `tests/` |
| Dec 27 | data-quality checks | checks pass on a fresh pull, fail on a doctored fixture | the fixtures |
| Jan 3 | extraction prompt | dev-split F1 beats baseline by a set margin | `evals/golden/`, test split |
| Jan 6 | rule matcher | matcher unit tests exit 0 | `tests/` |
| Jan 10 | matching fixes | matching eval improves, faithfulness judge doesn't drop | `evals/profiles/`, judge prompt |
| Jan 13 | CI | GitHub Actions green on a PR | workflow can't skip steps |

Write each one from `.claude/loops/_template.md`.

## Two traps to watch

**Overfitting the golden set.** A loop that tunes the prompt against all 30 labeled trials
will "pass" by memorizing them. Split the labels before the first extraction run:
about 20 dev and 10 test. Loops only see dev. You run the test split yourself, once per
week, and that number goes in the README.

**A loop is not a review.** A loop finishing means the check passed, not that you
understand the diff. Every loop still ends in the normal review at the ticket's tier and a
tutor session. Keep the PR template's "understanding check" for yourself, written without AI.

## Loop log
Add one row per loop run. This becomes interview material.

| Date | Ticket | Goal | Iterations | Result | What I learned |
|---|---|---|---|---|---|
