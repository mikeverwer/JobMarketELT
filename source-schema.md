# Source Schema: Scored Job Posting Record

This is the record shape produced by the `Parse Score` node in `JobSearchPipeline`,
one record per job posting per daily run. This is the record that should land in
BigQuery as the raw/landing table for the downstream ELT pipeline.

## Fields

| Field | Type (BigQuery) | Nullable | Description |
|---|---|---|---|
| `job_id` | STRING | No | Stable unique identifier. Sourced from JSearch's `job_id`; falls back to a composite slug (`employer-title`) if JSearch omits it. **Primary key.** Not currently in the output — see fixes below. |
| `scored_at` | TIMESTAMP | No | UTC timestamp of when this record was scored. Not currently in the output — see fixes below. |
| `title` | STRING | No | Job title as returned by JSearch. |
| `company` | STRING | No | Employer name. |
| `location` | STRING | No | Formatted display string, e.g. `"Toronto, Ontario CA"` or `"Remote"`. Not decomposed into separate city/region/country fields at this stage. |
| `is_remote` | BOOL | No | From JSearch `job_is_remote`. |
| `employment_type` | STRING | No | E.g. `"FULLTIME"`, `"CONTRACTOR"`, or `"Not specified"`. |
| `apply_link` | STRING | No | Application URL. |
| `posted` | STRING | Yes | JSearch's `job_posted_at_datetime_utc` (ISO 8601), or the literal string `"Unknown"` if absent. Cast to TIMESTAMP in staging; treat `"Unknown"` as NULL. |
| `salary_min` | FLOAT64 | Yes | From JSearch `job_min_salary`. NULL when not listed. |
| `salary_max` | FLOAT64 | Yes | From JSearch `job_max_salary`. NULL when not listed. |
| `llm_score` | INT64 | No | Model's raw holistic 1-10 score, prior to weighting or gating. Preserved for comparison against `match_score`. |
| `match_score` | INT64 | No | Final weighted score, 0-10. Computed as a weighted sum of the five `dimensions` fields, then capped if `gated` is true. This is the score used for ranking. |
| `match_reason` | STRING | No | Free-text justification from the model, 2-4 sentences. |
| `key_skills` | ARRAY<STRING> | No | Skills the model identified as relevant to the posting. May be empty. |
| `experience_level` | STRING | No | One of `"junior"`, `"mid"`, `"senior"`, or `"unknown"`. Forced to `"senior"` when `gated` is true, regardless of model output. |
| `salary_estimate` | STRING | No | Free-text estimate from the model when no explicit salary was listed, e.g. `"N/A"` or a range. |
| `red_flags` | ARRAY<STRING> | No | Concerns or disqualifiers identified by the model or the gate logic. May be empty. |
| `dimensions` | STRUCT | No | Five sub-scores, each INT64 0-10: `skill_match`, `seniority_fit`, `location_fit`, `growth_signal`, `comp_fit`. `location_fit` is always the deterministic pre-computed value, never the model's own judgment. |
| `gated` | BOOL | No | True if the posting was flagged as outside target seniority and hard-capped. |
| `gate_reason` | STRING | Yes | Human-readable reason for the gate, e.g. `"Senior or lead role — outside target seniority"`. NULL when `gated` is false. |

## Sample record

```json
{
  "job_id": "abc123xyz",
  "scored_at": "2026-07-26T12:03:41.000Z",
  "title": "Junior Data Engineer",
  "company": "Acme Analytics",
  "location": "Toronto, Ontario CA",
  "is_remote": false,
  "employment_type": "FULLTIME",
  "apply_link": "https://example.com/jobs/12345",
  "posted": "2026-07-24T09:00:00.000Z",
  "salary_min": 65000,
  "salary_max": 78000,
  "llm_score": 7,
  "match_score": 8,
  "match_reason": "Strong overlap in Python, SQL, and ETL fundamentals. dbt and Airflow listed as required but posting frames them as trainable within 90 days.",
  "key_skills": ["Python", "SQL", "dbt", "Airflow"],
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

- `location` is a single formatted string, not decomposed into city/region/country.
  If dbt staging models need to filter or group by region, that parsing either
  happens in a dbt staging model or gets added upstream in `Parse Jobs`.
- The full job `description` text is not present on the scored record — it's
  used during scoring in `Prepare Score Request` but dropped afterward. If the
  downstream pipeline ever wants the raw description (e.g. for the embedding/
  retrieval stage), it will need to be added back into `Parse Score`'s output
  or captured separately at the `Parse Jobs` stage.
- `posted` and `scored_at` are both UTC but in different formats until the
  fixes above land — worth normalizing both to TIMESTAMP at staging.
