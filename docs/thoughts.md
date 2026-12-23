# Claude's review of the plan (Dec 22, 2026)

## Decisions (Allen, Dec 22)
- **Core accepted:** ingestion and quality checks, Pydantic schema, golden labels, LLM
  extraction, extraction eval, rule matcher, matching eval, FastAPI, CI, Docker Compose.
- **Redis and LangGraph move into scope** to learn them, even though the project could
  get by without them.
- **Free only. Nothing paid.** What that changes:
  - LLM: no Bedrock and no paid Claude API. Proposed: a local model through Ollama
    (free, runs on the M2 Pro). To decide by Jan 1.
  - Deploy: no AWS. The project runs with `docker compose up` and a recorded demo.
    Free hosting is optional later.
  - CI: GitHub Actions is free for public repos. CI evals use recorded LLM outputs, so
    they don't need a model running in CI.
  - Langfuse: only the free self-hosted or free hobby tier, and still a stretch goal.
- **Still stretch:** Airflow, Langfuse, React, free hosting.

## Short version
The idea is strong: a real problem, data that's public and free, and an objective way
to measure the work (evals). The core, ingest → extract → match → measure, is one of
the few AI projects where you can show numbers that mean something. The risk is
breadth. The plan has about 20 technologies in about 100 hours. Each day adds a new
tool, so there's little time to understand any of them, and understanding is the whole
point after MTSI.

## What's strong
- **Evals are built in.** "Extraction F1 went from 0.71 to 0.86" is a real interview
  story. Most student AI projects can't say whether they work.
- **A deterministic matcher with the LLM only for unclear criteria** is the right call.
  It's cheaper and easier to test, and you can explain it.
- **Quoting the trial's text** makes every answer checkable. It's a good answer to
  "how do you handle hallucination?"
- **One condition (type 2 diabetes)** keeps the domain small enough to label.
- **The workflow** (ticket, branch, plan, review, tutor, explain the diff) is what
  fixes the Overlook problem, if you actually hold to it.

## What I'd change

### 1. Split the plan into a core and stretch goals
Core, which has to work and you must be able to explain deeply:
ingestion and quality checks, Pydantic schema, golden labels, LLM extraction,
extraction eval, rule matcher, matching eval, FastAPI, CI, Docker Compose.

Stretch, only if the core is done and understood:
Airflow, Redis, Langfuse, LangGraph, React, AWS deploy, Lambda geocoding.

If Jan 18 comes with a solid core and no AWS, that's a better project than all 20
tools half understood.

### 2. Airflow is heavy for this job
A few thousand trials once a night is a scheduled script. Airflow in Docker Compose adds
a scheduler, a webserver and a metadata database, and eats a day of setup. Start with a
plain script run by cron or a scheduled GitHub Action. Add Airflow later if you want it
on the resume. The data-quality checks matter more than the scheduler.

### 3. Redis and the Lambda are there for the resume, not the project
Caching extraction results is a database table keyed by trial ID and last-update date,
and the plan already needs that for "only re-extract changed trials." Redis rate
limiting at zero traffic is decoration. Moving geocoding into Lambda behind API Gateway
adds a service for one function call. Interviewers ask "why did you use X?", so skip
anything you can't answer.

### 4. "Almost everything is free" isn't true for the AWS part
Fargate tasks, RDS and a load balancer cost money every hour they run, roughly tens of
dollars a month after any free credits run out. Check AWS's current free-tier terms when
you open the account. Set the billing alert on day one (the plan already says to), and
plan to tear the stack down after you record the demo. Also consider calling Claude
through the Anthropic API directly: it skips Bedrock setup. Keep Bedrock only if the AWS
name matters to you.

### 5. Hand-labeling will take longer than two days
A trial's eligibility list often has 20 to 40 criteria. Labeling one carefully into the
schema can take 20 to 40 minutes, so 15 in a day is 5 to 10 hours. Options: label 20
instead of 30, or start labeling while ingestion is being built. Whatever you choose,
split dev and test before the first extraction run (see ai-workflow.md).

### 6. Ask whether you need an agent at all
The deterministic matcher plus one LLM call per unclear criterion may do everything the
LangGraph agent does. Build that first. Add the agent only if a real case needs
multiple steps, like "look up the trial details, then re-check." You'll need to explain
why it's an agent and not a function.

### 7. Ten agents is a lot to keep straight
The plan staggers them, which helps. Some overlap (code-reviewer and safety-reviewer,
tutor and interview-prep). Write each one only when you've felt the need for it.

### 8. Add buffer
28 days straight through Christmas and New Year with one catch-up day at the end. Make
each Sunday half a buffer day, or something will slip and the Week 4 polish will turn
into a rush. Spring semester starts right after Jan 18.

## Where the "building with AI" loop fits
See docs/ai-workflow.md for the full map. In short: each stage of the PDF starts in the
week the project first needs it, the three checks (tests, extraction eval, matching eval)
are what make loops possible, and the two traps are tuning against the whole golden set
and treating a passing loop as a finished review.

## Suggested first day (today)
1. Read and edit CLAUDE.md. It's a draft, and it should sound like your rules.
2. Install uv (`brew install uv`). It isn't on this machine yet.
3. Decide on the core-vs-stretch split above before writing tickets.
4. Create the GitHub repo and Projects board.
5. Write the first five agents together with Claude, one at a time (see .claude/agents/README.md).
