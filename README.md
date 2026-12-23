# Clinical Trial Matcher

Matches a de-identified patient profile to recruiting trials on ClinicalTrials.gov. Each
eligibility criterion comes back marked met, not met or unknown, quoted from the trial's own
text. It gives information only and never medical advice.

Status: folder set up Dec 22, 2026. No code yet.

- Plan: [docs/reference/winter-break-plan.pdf](docs/reference/winter-break-plan.pdf)
- How AI is used to build this: [docs/ai-workflow.md](docs/ai-workflow.md)
- Review of the plan: [docs/thoughts.md](docs/thoughts.md)

## Layout
```
src/trial_matcher/   ingest, extract, search, match, agent, api
tests/               unit tests (the LLM is mocked, so they run offline)
evals/golden/        hand-labeled trials (the extraction answer key)
evals/profiles/      test patients with expected matches
pipeline/dags/       nightly ingestion
frontend/            React + TypeScript
infra/               Docker and AWS
docs/plans/          one plan-mode plan per ticket
.claude/             agents, loop template, bug drills (git-ignored)
```
