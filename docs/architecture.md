# Architecture

Not written yet. The architecture-guide agent keeps this up to date as each part is built.
By Jan 18 you should be able to explain every arrow in it without notes.

Planned flow:

ClinicalTrials.gov API v2 → ingest (nightly) → Postgres (raw eligibility text)
→ extract (LLM → structured rules) → search (pgvector + full-text)
→ match (rules first, LLM for unclear criteria) → API → frontend
evals/ score extraction and matching on every PR.
