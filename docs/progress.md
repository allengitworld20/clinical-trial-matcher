# Progress log

Read this instead of scrolling back through chat. Newest first.
Claude updates it at the end of each session; you can edit it any time.

## Next up
- [ ] Write the first 5 agents, one at a time: tutor, bug-drill, architecture-guide,
      code-reviewer, test-writer
- [ ] Then start ticket #1 (Python tooling)

## Decisions
- **Dec 22:** core accepted (see docs/thoughts.md). Redis and LangGraph added to learn
  them. Free only, nothing paid: no Bedrock or AWS. Proposed LLM: Ollama, running locally;
  decide by Jan 1.
- **Dec 22:** `Week` field on the board (single select or iteration). `Risk tier` field:
  Low / Medium / High.
- **Dec 24:** project lives in `~/Projects/clinical-trial-matcher`, outside iCloud
  Documents, so the `.venv` doesn't break.

## Done
- **Dec 24:** posted Week 1 tickets as issues #1–#10 on the board (Todo, with Risk tier and Week set). Fixed the Risk tier field (it had one option, "Low, Medium and High"). Week 1 is about 2 days behind; tickets 9 and 10 moved to Dec 29 to 30.
- **Dec 24:** checked the remote and commit history; moved the folder back to ~/Projects.
- **Dec 22:** folder skeleton, draft CLAUDE.md, docs, loop template, PR template.
  Repo pushed: github.com/allengitworld20/clinical-trial-matcher (public).
  Projects board created and linked, with Risk tier and Week fields.
  uv 0.14.0 installed with the official installer, not Homebrew, which builds from
  source on macOS 14.

## Setup notes for this Mac
- Homebrew builds from source on macOS 14 and can take hours. Prefer official
  installers or prebuilt downloads.
- uv lives in `~/.local/bin`.
