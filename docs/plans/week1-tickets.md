# Week 1 tickets (posted Dec 24)

Posted as GitHub issues #1–#10, and the numbers below match the issue numbers.
The issues on GitHub are now the source of truth: edit there, not here.

**Schedule note:** Dec 22 to 23 went to setup (repo, board, uv), and the AWS day is gone
because the project is free only. That leaves Week 1 about two days behind. That's
normal, and it's why tickets 9 and 10 are pushed to Dec 29 to 30 below.

---

## 1. Set up Python tooling
**Day:** Wed Dec 24 · **Risk:** Low · **Week:** W1

**What:** make the repo a uv project with ruff (lint and format), mypy (type checks),
pytest (tests) and pre-commit (runs the checks before each commit).

**Done when:**
- [ ] `uv run pytest`, `uv run ruff check .` and `uv run mypy src` all run cleanly
- [ ] `pre-commit` blocks a commit that fails ruff
- [ ] the Commands section of CLAUDE.md is filled in
- [ ] you can explain what `pyproject.toml` and `uv.lock` are for

---

## 2. Write the first 5 Claude Code agents
**Day:** Wed Dec 24 · **Risk:** Low · **Week:** W1

**What:** tutor, bug-drill, architecture-guide, code-reviewer and test-writer, written
one at a time in `.claude/agents/`.

**Done when:**
- [ ] 5 agent files exist, and each one has been tried once
- [ ] review agents (code-reviewer) have read-only tools
- [ ] you can say what each agent is for and when you'd call it

---

## 3. Run Postgres with pgvector in Docker Compose
**Day:** Thu Dec 25 · **Risk:** Low · **Week:** W1

**What:** a `docker-compose.yml` with one Postgres service that has pgvector installed.

**Done when:**
- [ ] `docker compose up -d db` starts it, and `CREATE EXTENSION vector;` works
- [ ] the password lives in `.env` (git-ignored), with a `.env.example` committed
- [ ] data survives `docker compose down` / `up` (named volume)
- [ ] you can explain what a container, an image and a volume are

---

## 4. Explore the ClinicalTrials.gov API by hand
**Day:** Thu Dec 25 · **Risk:** Low · **Week:** W1

**What:** read the API v2 docs and pull 50 type 2 diabetes trials yourself with `curl`,
before any script exists. The goal is to learn what the data looks like.

**Done when:**
- [ ] the raw JSON is saved in `data/samples/`
- [ ] `docs/data-notes.md` lists the fields you'll use (ID, status, conditions, sites,
      eligibility text, last-update date) and anything surprising
- [ ] you can explain pagination (`pageToken`) and which filter limits results to
      recruiting trials

---

## 5. Write user stories and confirm the condition
**Day:** Fri Dec 26 · **Risk:** Low · **Week:** W1

**What:** 5 user stories ("As a caregiver, I want ... so that ...") and a final pick of
type 2 diabetes as the starting condition.

**Done when:**
- [ ] `docs/user-stories.md` has 5 stories, each with a way to check it's met
- [ ] the condition is recorded in docs/progress.md under Decisions

---

## 6. Design the database schema
**Day:** Fri Dec 26 · **Risk:** High (it's a database migration) · **Week:** W1

**What:** tables for trials, conditions, sites and raw eligibility text, plus a record
of each ingestion run.

**Done when:**
- [ ] a migration creates the tables in the Docker Postgres
- [ ] `docs/architecture.md` has the table diagram and one line on why each table exists
- [ ] you've read every line, and can explain each primary key, foreign key and index

---

## 7. Build the ingestion script with tests
**Day:** Sat Dec 27 · **Risk:** Medium · **Week:** W1

**What:** a script that pulls recruiting type 2 diabetes trials from the API and saves
them using the schema from ticket 6.

**Done when:**
- [ ] 50+ trials saved, with conditions, sites and eligibility text
- [ ] `uv run pytest tests/ingest` passes, with the HTTP calls mocked so tests run offline
- [ ] running it twice creates no duplicates
- [ ] tutor session on the ingestion code is done

---

## 8. Add incremental updates (first loop)
**Day:** Sun Dec 28 · **Risk:** Medium · **Week:** W1

**What:** on later runs, fetch only trials updated since the last successful run.
Built as your first loop, using `.claude/loops/_template.md`.

**Done when:**
- [ ] `uv run pytest tests/ingest` exits 0 (the loop's goal), with `tests/` protected
- [ ] a second run right after the first fetches nothing new
- [ ] a row is added to the loop log in docs/ai-workflow.md
- [ ] first easy bug drill, fixed by you

**Also Sunday:** a repo-reading session (clone an open-source Python project, trace one
feature end to end).

---

## 9. Add data-quality checks
**Day:** Mon Dec 29 (moved from Dec 27) · **Risk:** Medium · **Week:** W1

**What:** checks for missing eligibility text, duplicate trials, and saved counts that
don't match what the API reported. Add the data-quality-checker agent.

**Done when:**
- [ ] the checks pass on a fresh pull
- [ ] the checks fail on a deliberately broken fixture
- [ ] each check's failure message says what's wrong and where

---

## 10. Run ingestion nightly
**Day:** Tue Dec 30 (moved from Dec 28) · **Risk:** Medium · **Week:** W1

**What:** run ingestion and the checks automatically once a night. Use a simple
scheduler on your Mac (cron or launchd). Airflow is a stretch goal now.

**Done when:**
- [ ] it runs on schedule and writes a log you can read the next morning
- [ ] a failed check makes the run report a failure instead of passing silently
- [ ] you can explain how the scheduler starts the job

**Note:** this only runs while your Mac is on. That's fine for a demo project, and
worth saying in the README.
