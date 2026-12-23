# Agents

Empty on purpose. Each agent gets written when the plan first needs it, so you learn
what each one is for before the next arrives. Write them together with Claude:
Claude drafts, you edit and explain what each one does.

| Agent | Added | Job |
|---|---|---|
| tutor | Dec 22 | quizzes you on a diff before it merges |
| bug-drill | Dec 22 | plants a bug in `.claude/drills/`, never tells you the answer |
| architecture-guide | Dec 22 | keeps docs/architecture.md honest, explains how parts connect |
| code-reviewer | Dec 22 | reviews a branch at its ticket's risk tier |
| test-writer | Dec 22 | writes tests from the plan, before or beside the code |
| data-quality-checker | Dec 27 | reads pipeline check output, flags bad ingests |
| eval-analyst | Jan 2 | reads eval failures and groups them into patterns |
| interview-prep | Jan 11 | asks interview questions about this repo |
| safety-reviewer | Jan 13 | high-tier review of guardrails, PII and refusals |
| docs-writer | Jan 17 | README and write-ups |

Tip: give review agents (code-reviewer, safety-reviewer) read-only tools, so the
reviewer can't quietly "fix" what it was supposed to judge.
