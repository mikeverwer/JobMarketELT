# Warehouse Pipeline Project: Big-Picture Roadmap

## Why this project

Across nearly every job posting evaluated in this job search, one gap recurs more than any other: the dbt / Airflow / cloud data warehouse trio. It is what separated Tier 1 fits (SOCAN, Imagine Communications, Providius) from postings that scored 40-45% despite reasonable SQL and Python overlap (Hotspex, Citylitics, Scotiabank, WTW). Closing this gap directly, rather than a peripheral one, is the highest-leverage next portfolio move.

## Scaffolding decision

Build on top of the existing n8n job-search agent rather than starting from a fresh dataset.

- The agent already produces live, continuously arriving data (daily scored job postings via JSearch). Most dbt/Airflow portfolio projects run on a static Kaggle CSV, which reads as a tutorial exercise to anyone screening juniors. A real, recurring feed is a harder and more credible problem to solve.
- It extends an existing portfolio narrative rather than fragmenting into an unrelated fourth project.

**Architectural principle:** avoid the appearance of two orchestrators doing the same job. n8n keeps doing exactly what it does today (ingest, dedupe, LLM-score, email digest) unchanged. Everything new is a separate downstream layer that n8n feeds into: a warehouse, transformed with dbt, orchestrated by Airflow. This is a normal real-world separation of concerns (ingestion tool vs. ELT/orchestration layer), and being able to explain why they're separate is itself a good interview answer.

## Platform choice: BigQuery over Snowflake

Snowflake shows up more often by name in saved postings (e.g. Imagine Communications), but its free tier is a time-boxed trial credit that can run dry or expire mid-project. BigQuery's sandbox tier is free indefinitely with no card on file, which matters for a pipeline that needs to keep running daily for several weeks while it's being built. The underlying SQL and warehouse concepts learned are transferable either way.

## Milestones

### Milestone 0 — Foundation
Set up the new platforms before writing any pipeline code.
- BigQuery sandbox account
- Airflow running locally via Docker Compose (reusing existing Docker fluency from n8n)
- dbt Core installed with the BigQuery adapter
- Decide the exact landing point (which BigQuery dataset/table) before building anything downstream

### Milestone 1 — Extend the n8n pipeline into a landing zone
The only touchpoint with the existing, working system.
- Add an export step to the current n8n workflow (HTTP request node or a small Python script)
- Append each day's scored postings into a raw BigQuery table with a load timestamp
- n8n's scoring logic and email digest keep running exactly as they do today
- Extend `Parse Score`'s output with an explicit `required_years_experience` field and a `required_skills` field (skills the posting explicitly states as required, distinct from `key_skills`'s relevance judgment), so this is captured at the source instead of reconstructed later from description text that's already discarded

### Milestone 2 — dbt staging and core models
- Staging models that clean and type the raw fields
- Dimension models for skills, companies, locations
- A fact table of scored postings
- dbt tests: not-null, uniqueness, referential integrity

### Milestone 2.5 — Personal application tracking (parallel track)
Closes the loop between what the pipeline predicts (match_score, key_skills, dimensions) and what actually happens when applying. Unlike the rest of the pipeline, this table isn't populated by n8n or dbt, it's maintained by hand.
- A new `applications` table in `job_search_raw`: `job_id`, `applied`, `applied_date`, `cover_letter_used`, `interview_stage`, `stage_updated_at`, `notes`
- `job_id` links back to `scored_postings`, so later dbt models can join predicted fit against actual outcome
- Entry mechanism: a PowerShell script wrapping the `bq` CLI (Google Cloud SDK), using `MERGE` to upsert by `job_id` as interview stages change over time
- Open decision, not urgent: `bq` CLI script vs. linking a Google Sheet as an external BigQuery table, for lower-friction day-to-day entry

### Milestone 3 — Historical trend layer (the differentiator)
This is what turns the project from a generic dbt exercise into something with a real narrative.
- dbt snapshots (SCD Type 2) to track changes over time: a posting's score changing, a company reposting, a new skill requirement appearing
- A "skill demand over time" mart — automating the exact kind of skill-gap frequency analysis used to justify this project in the first place, but as a live, queryable pipeline
- With Milestone 2.5's `applications` table in place, this mart can also answer "am I getting further in postings where match_score was high" and "which required skills show up in postings that led to interviews", not just skill-frequency trends in isolation

### Milestone 4 — Airflow orchestration
- A DAG owning the full cycle: load raw data, run dbt, run dbt tests, alert on failure
- This is where the actual Airflow learning happens: operators, scheduling, dependency graphs
- Replaces n8n's cron only for this downstream pipeline; n8n's own schedule is untouched

### Milestone 5 — Analytics output
- Point Tableau at the marts
- Build a market-trends dashboard: skill-demand frequency over time, gap trends per target role
- An application funnel view: match_score and required_skills against actual interview_stage outcomes
- Reuses existing Tableau depth on genuinely new underlying data plumbing

### Milestone 6 — Documentation and portfolio article
- Same conventions as the other three flagship projects: README, environment files, portfolio article
- Same rigor-first framing already used elsewhere (transparent scope, honest about what's automated vs. hand-built)
- GitHub repo made public

## Architecture at a glance

```mermaid
flowchart TD
    A[JSearch API] --> B

    subgraph B[n8n agent — existing]
        B1[Ingest & dedupe]
        B2[LLM scoring]
        B3[Email digest]
        B1 --> B2 --> B3
    end

    B --> C[Raw landing zone<br/>BigQuery staging table]
    C --> D[Airflow DAG<br/>orchestrates the pipeline]
    E[Applications table<br/>manual entry via PowerShell + bq CLI] -.-> F
    D --> F[dbt models<br/>staging → snapshots → marts]
    F --> G[Tableau dashboard<br/>skill demand trends, application funnel]
```

## Notes for next steps

- Milestones 0 and 1 carry the most unfamiliar-platform friction (three new tools at once) and are the best candidates for a granular, week-by-week breakdown when ready.
- Milestone 3's snapshot design is worth scoping carefully before writing code, since it depends on exactly what "change" means for a job posting (score change vs. status change vs. requirement change).
- Milestone 2.5's entry mechanism (bq CLI script vs. Google Sheet external table) is worth deciding once the applications table is actually being used day to day, not before.
