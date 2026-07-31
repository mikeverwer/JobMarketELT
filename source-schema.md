# Source Schema: Scored Job Posting Record

This is the record shape produced by the `Parse Score` node in `JobSearchPipeline`,
one record per job posting per daily run. This is the record that should land in
BigQuery as the raw/landing table for the downstream ELT pipeline.

This revision reflects the Milestone 1 field expansion: `description`,
`required_years_experience`, `required_skills_keyword`, and `required_skills_llm`
have been added, and the `posted` field's type has been corrected (see Known gaps).

## Fields

| Field | Type (BigQuery) | Nullable | Description |
|---|---|---|---|
| `job_id` | STRING | No | Stable unique identifier. Sourced from JSearch's `job_id`; falls back to a composite slug (`employer-title`) if JSearch omits it. **Primary key.** |
| `scored_at` | TIMESTAMP | No | UTC timestamp of when this record was scored. Set in `Parse Score` via `new Date().toISOString()`. |
| `title` | STRING | No | Job title as returned by JSearch. |
| `company` | STRING | No | Employer name. |
| `location` | STRING | No | Formatted display string, e.g. `"Toronto, Ontario CA"` or `"Remote"`. Not decomposed into separate city/region/country fields at this stage. |
| `is_remote` | BOOL | No | From JSearch `job_is_remote`. |
| `employment_type` | STRING | No | E.g. `"FULLTIME"`, `"CONTRACTOR"`, or `"Not specified"`. |
| `description` | STRING | No | Full job description text, cleaned (newlines/tabs collapsed, quotes normalized) in `Parse Jobs`. Falls back to `"No description available"` if JSearch omits it. **Currently still hard-truncated to 1200 words** — see Known gaps. |
| `apply_link` | STRING | No | Application URL. |
| `posted` | TIMESTAMP | Yes | From JSearch's `job_posted_at_datetime_utc` (already ISO 8601). NULL when JSearch doesn't provide a posting date, via `job.job_posted_at_datetime_utc \|\| null` in `Parse Jobs`. Previously stored as STRING with a literal `"Unknown"` placeholder — see Known gaps for why this changed. |
| `salary_min` | FLOAT64 | Yes | From JSearch `job_min_salary`. NULL when not listed. |
| `salary_max` | FLOAT64 | Yes | From JSearch `job_max_salary`. NULL when not listed. |
| `llm_score` | INT64 | No | Model's raw holistic 1-10 score, prior to weighting or gating. Preserved for comparison against `match_score`. |
| `match_score` | INT64 | No | Final weighted score, 0-10. Computed as a weighted sum of the five `dimensions` fields, then capped if `gated` is true. This is the score used for ranking. |
| `match_reason` | STRING | No | Free-text justification from the model, 2-4 sentences. |
| `key_skills` | ARRAY<STRING> | No | Skills the model identified as most relevant to judging *this candidate's* fit — not a neutral inventory of the posting. Used for the email digest. May be empty. |
| `required_skills_keyword` | ARRAY<STRING> | No | Skills matched deterministically in `Parse Jobs` against a fixed watchlist (word-boundary match against the posting description). Reproducible, but limited to whatever is on the watchlist. May be empty. |
| `required_skills_llm` | ARRAY<STRING> | No | Every skill/tool/technology the model judged as explicitly required by the posting, independent of candidate fit, normalized to a common name (e.g. "AWS Redshift" and "Amazon Redshift" both become "Redshift"). Recall-oriented counterpart to `required_skills_keyword`; the two are stored raw and unreconciled — reconciling them (synonym mapping, dedup) is a dbt-layer job, not done here. May be empty. |
| `required_years_experience` | INT64 | Yes | Highest years-of-experience figure found anywhere in the description (regex scan for patterns like "5+ years"), not the first one found — postings sometimes attach different YOE numbers to different tools. NULL if no such figure appears. Best-effort single-number summary, not a rigorous per-skill parse. |
| `experience_level` | STRING | No | One of `"junior"`, `"mid"`, `"senior"`, or `"unknown"`. Forced to `"senior"` when `gated` is true, regardless of model output. |
| `salary_estimate` | STRING | No | Free-text estimate from the model when no explicit salary was listed, e.g. `"N/A"` or a range. |
| `red_flags` | ARRAY<STRING> | No | Concerns or disqualifiers identified by the model or the gate logic. May be empty. |
| `dimensions` | STRUCT | Yes | Five sub-scores, each INT64 0-10: `skill_match`, `seniority_fit`, `location_fit`, `growth_signal`, `comp_fit`. `location_fit` is always the deterministic pre-computed value, never the model's own judgment. Parse failure sets values to `NULL` |
| `gated` | BOOL | No | True if the posting was flagged as outside target seniority and hard-capped. |
| `gate_reason` | STRING | Yes | Human-readable reason for the gate, e.g. `"Senior or lead role — outside target seniority"`. NULL when `gated` is false. |

*In BigQuery, NOT NULL cannot be applied to `ARRAY` fields since NULL arrays get stored as empty arrays. In the above list, these fields are described as not nullable which is structurally true despite not having the enforcement in BigQuery.*

## Sample record

```json
{
  "job_id": "test-manual-001",
  "scored_at": "2026-07-31T19:22:10.123Z",
  "title": "Junior Data Engineer",
  "company": "Test Co",
  "location": "Toronto, Ontario CA",
  "is_remote": false,
  "employment_type": "FULLTIME",
  "description": "We are looking for a Junior Data Engineer to join our growing analytics team. You will work with Python, SQL, and dbt to build and maintain our data pipelines... [truncated in this example; full field is the cleaned, single-line job description text]",
  "apply_link": "https://example.com/jobs/12345",
  "posted": "2026-07-24T09:00:00.000Z",
  "salary_min": 65000,
  "salary_max": 78000,
  "llm_score": 7,
  "match_score": 8,
  "match_reason": "Strong overlap in Python, SQL, and ETL fundamentals. dbt and Airflow listed as required but posting frames them as trainable within 90 days.",
  "key_skills": ["Python", "SQL", "dbt", "Airflow"],
  "required_skills_keyword": ["Python", "SQL", "dbt", "Airflow"],
  "required_skills_llm": ["Python", "SQL", "dbt", "Airflow", "PostgreSQL", "Docker"],
  "required_years_experience": 3,
  "experience_level": "junior",
  "salary_estimate": "N/A",
  "red_flags": [],
  "dimensions": {
    "skill_match": 8,
    "seniority_fit": 9,
    "location_fit": 8,
    "growth_signal": 7,
    "comp_fit": 6
  },
  "gated": false,
  "gate_reason": null
}
```

## Known gaps for later consideration

- `location` is a single formatted string, not decomposed into city/region/country. If dbt staging models need to filter or group by region, that parsing either happens in a dbt staging model or gets added upstream in `Parse Jobs`.
- `required_skills_llm` comes from a locally-run `qwen2.5:7b-instruct` model rather than a frontier hosted model. Expect it to be noisier and less consistent than `required_skills_keyword`, especially early on — treat it as an exploratory recall signal to be cleaned up in dbt (via a seed-based synonym table), not a trustworthy field on its own yet.
