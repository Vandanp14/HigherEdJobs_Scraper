# Resume Description — HigherEdJobs Review

Analysis date: 2026-10-24. Based on inspection of source code, tests, local SQLite data, and Git history (7 commits, 2026-09-14 to 2026-09-28, all authored by `Vandanp14`).

---

## A. Project Title

**HigherEdJobs Review — Job Discovery Scraper & Visa-Sponsorship Classification Dashboard**

## B. One-Line Summary

A local full-stack tool that uses Playwright to scrape university job listings from two job boards (HigherEdJobs and the AIR Career Center), stores them in SQLite, flags visa-sponsorship wording with a versioned rule-based NLP classifier that cites its evidence, and shows the results in a filterable React/TypeScript review dashboard served by a FastAPI API.

---

## C. Recommended Resume Entry

**HigherEdJobs Review** | Python, FastAPI, Playwright, BeautifulSoup, SQLite, React, TypeScript, Vite

- Built a full-stack job-discovery tool (FastAPI + React/TypeScript + SQLite) that scrapes two university job boards with Playwright, follows each listing to its detail page, and merges the results into a single filterable review queue. Runs 8 overlapping keyword-search groups and deduplicates cross-query matches through a many-to-many `job_search_matches` table and canonical-URL/source-ID unique indexes.
- Designed a deterministic, versioned sponsorship classifier in Python regex that splits descriptions into sentences while protecting abbreviations, ranks matches across 5 categories (explicit denial > possible > likely-no > review > no mention), and stores the exact source sentence and paragraph as evidence for every decision. Covered it with 9 parametrized and precedence pytest cases built from real university denial wording.
- Built resilient HTML parsers that read schema.org JSON-LD `JobPosting` data first and fall back to semantic selectors. The parsers normalize relative and absolute dates without inventing missing ones, reject unsafe URLs, and raise explicit errors when markup changes or a bot check appears, so a failed page load is never mistaken for "no sponsorship mention."
- Added a second job source with an in-place SQLite schema migration (`PRAGMA table_info` + `ALTER TABLE`) and source-scoped unique indexes. Upserts use `COALESCE`/`CASE` rules so reruns never reset user application status or notes and never downgrade a captured description. 17 fixture-based pytest/TestClient tests cover parsing, migration, the API, and re-scrape behavior.

---

## D. Technical Skills Demonstrated

### Substantial hands-on use (in the code you wrote)
| Area | Evidence |
|---|---|
| **Python 3.11+** (dataclasses, type hints, async/await, generators) | `backend/app/*.py` |
| **Web scraping / browser automation — Playwright (async)** | `scraper.py`: browser contexts, role-based locators, pagination loop, saved-session `storage_state`, rate limiting |
| **HTML parsing — BeautifulSoup** | `parser.py` (412 lines): JSON-LD extraction, `data-th` cell mapping, labeled-value extraction |
| **Regex-based text classification / NLP rules** | `classifier.py`: trigger, negative, positive, and "likely" pattern sets; sentence segmentation |
| **SQL / SQLite schema design** | `database.py`: 5 tables, foreign keys with `ON DELETE CASCADE`, partial unique indexes, `ON CONFLICT ... DO UPDATE` upserts, `EXISTS` subqueries, `GROUP_CONCAT`, dynamic parameterized filters, pagination |
| **Schema migration** | `Database._migrate_columns` — idempotent additive migration with backfill |
| **REST API design — FastAPI + Pydantic** | `main.py`: 10 endpoints, request models, 404 handling, CORS, static frontend mount |
| **React + TypeScript** | `frontend/src/main.tsx`: typed models, hooks (`useState`/`useEffect`/`useMemo`), debounced fetch, run-progress timer, expandable evidence rows |
| **Testing — pytest, parametrize, FastAPI TestClient, HTML fixtures** | `backend/tests/` (17 tests, all passing via `python -m pytest`) |
| **Data integrity / defensive design** | No date invention, explicit `Pending`/`Complete`/`Failed` states, user state preserved across reruns |

### Supporting / lighter use
- Vite build tooling, CSS, lucide-react icons, python-dotenv config, `argparse` CLI (`scripts/manage-data.py`), Ruff configuration, Bash (`scripts/codegen.sh`).

### Incidental dependencies (not resume skills on their own)
- Tailwind CSS and daisyUI are listed in `package.json`, but the UI mostly uses custom CSS classes. `python-dateutil` and `uvicorn` are used as libraries.

### Engineering concepts
- Separation of concerns (navigation in `scraper.py`, parsing in `parser.py`, persistence in `database.py`, classification in `classifier.py`)
- Idempotent upserts and deduplication
- Explainable or auditable classification
- Fail-loud parsing when markup changes
- Polite scraping: sequential requests, configurable delay, and no CAPTCHA bypass

---

## E. Stronger Alternative Versions

### 1. Software Engineer / SWE Intern
- Built a full-stack job-discovery and review tool in Python (FastAPI, Playwright, SQLite) and React/TypeScript. It scrapes two job boards, classifies each posting's visa-sponsorship wording, and lets users filter and track applications in one dashboard.
- Designed a rule-based classifier with a severity ranking that reports the exact sentence behind each decision. Wrote parametrized tests from real denial wording to keep classification consistent as the rules change.
- Wrote 17 deterministic pytest tests using saved HTML fixtures and FastAPI TestClient. The tests cover parser edge cases, empty and changed markup, legacy-database migration, and preservation of user data across re-scrapes.

### 2. Backend / Full-Stack Engineer
- Designed a normalized SQLite schema (jobs, search groups, many-to-many query matches, sponsorship analysis, run history) with foreign-key cascades and partial unique indexes on `(source, source_job_id)` and `(source, source_url)`. This lets two job boards share one table without ID collisions.
- Wrote an idempotent startup migration that adds source columns to an existing database and backfills them without losing application status, notes, or first-seen timestamps. Validated it with a test that builds a legacy schema.
- Exposed 10 FastAPI endpoints with Pydantic validation and dynamic, parameterized SQL filtering by source, date window, search group, sponsorship signal, description state, and status, with sorting and pagination. These endpoints feed a typed React/TypeScript client with debounced queries.

### 3. Data Engineering / Automation
- Automated collection of job postings across 8 overlapping keyword queries and 2 sources with async Playwright. The pipeline handles pagination, follows detail pages, rate-limits requests, and records per-run metrics and per-listing errors in a `scrape_runs` table.
- Built an ETL-style parsing layer that prefers structured schema.org JSON-LD and falls back to HTML selectors. It normalizes relative dates ("3 days ago") and salary ranges, and it stores raw HTML next to normalized text so records can be re-processed.
- Made classification reproducible: every result stores a `classifier_version`, and a re-analysis endpoint re-scores all saved descriptions without scraping again. This makes it easy to compare rule changes against historical data.

---

## F. Evidence and Missing Information

### Evidence per recommended bullet

**Bullet 1 — full-stack, two sources, 8 groups, dedup**
- `backend/app/scraper.py` — `HigherEdJobsScraper.run` / `_run_group` (keyword fill, results parsing, "Next page" pagination loop, detail-page follow, per-group `seen` set); `AIRScraper.run`.
- `backend/app/config.py` — `SEARCH_GROUPS` (8 groups), `request_delay` minimum 0.5s.
- `backend/app/database.py` — `job_search_matches` table (composite PK `(job_id, search_group_id)`); `upsert` `ON CONFLICT ... DO UPDATE SET last_matched_at`; partial unique indexes `jobs_source_identity` and `jobs_source_url`.
- `backend/app/parser.py` — `canonical_url`, `canonical_air_url` (strips `utm_*`, normalizes JobCode URLs).
- Local data snapshot (`data/jobs.sqlite3`, read-only query): 258 query-match rows map to 163 distinct jobs, which shows cross-query overlap being merged.

**Bullet 2 — classifier**
- `backend/app/classifier.py` — `TRIGGER`, `NEGATIVE`, `POSITIVE`, `LIKELY` patterns; `sentences()` abbreviation protection (`U.S.`, `Dr.`); `classify()` ranks candidates 1–4 and takes the max; `Analysis.evidence` holds the exact sentence; `VERSION = "1.1.0"`.
- `backend/tests/test_classifier.py` — 7 parametrized denial cases + 2 precedence tests = 9 test cases.

**Bullet 3 — parsers**
- `parser.py` — `job_postings()` (recursive JSON-LD `@graph` walk), `parse_job` fallback selectors, `normalize_date` (relative dates, "do not invent" guard), `safe_url` (scheme, hostname, and credential checks), `checked_soup` (Incapsula/CAPTCHA detection → `AccessBlocked`), `ParseError` on unrecognized results.
- `scraper.py` — on `ParseError`/`AccessBlocked` the listing is saved with `description_status = "Failed"`.
- `frontend/src/main.tsx` — UI tells the user that "Description failed" is not the same as no mention.

**Bullet 4 — migration, upsert rules, tests**
- `database.py` — `_migrate_columns` (`PRAGMA table_info`, `ALTER TABLE ADD COLUMN`, backfill `UPDATE`); `upsert` uses `COALESCE(?, column)` and a `CASE` for `description_status`; `update_job` uses an allow-list of columns.
- `backend/tests/test_api.py::test_legacy_database_gets_source_columns_without_losing_identity`
- `backend/tests/test_air.py::test_source_identity_and_status_are_preserved_on_air_rerun`
- `backend/tests/test_description_filter.py::test_complete_description_is_not_downgraded_by_a_failed_refresh`
- Verified on 2026-10-24: `.venv/bin/python -m pytest` → **17 passed**.

### Implemented vs. partial vs. broken (be ready to discuss honestly)

| Status | Item |
|---|---|
| ✅ Works (tested) | AIR parsing; classifier; migration; upsert preservation; jobs/sources API; description filters |
| ✅ Worked in a real run | AIR run on 2026-09-28: 20 listings found, 20/20 descriptions captured, about 51s |
| ⚠️ Blocked in practice | HigherEdJobs: in the recorded run, the site's Incapsula bot check blocked detail pages. Locally, 18 of 161 HEJ jobs have complete descriptions and 143 are `Failed`. The code detects the block and does not try to bypass it. **Do not claim a HigherEdJobs success rate.** |
| ⚠️ No HEJ fixtures | Only AIR HTML fixtures exist. `parse_results`/`parse_job` for HigherEdJobs have no tests, though the README implies they do. |
| ⚠️ Dead code | `parser.next_page()` is unused (the scraper uses a Playwright role locator). `BackgroundTasks` is imported but unused. |
| ⚠️ Run-count bug | If a HEJ group raises partway through, its partial counts are lost. Run #1 recorded `jobs_discovered=0` even though 161 rows were stored. Per-detail HEJ errors are not added to the run's `errors` list (the AIR scraper does add them). |
| ⚠️ Synchronous runs | `POST /api/runs` blocks until scraping finishes (README says 8–15 min for about 150 listings), so there is no background job queue. |
| ⚠️ Orphan rows | `scripts/manage-data.py clear-jobs` does not enable `PRAGMA foreign_keys`, so cascades don't run. The local DB has 1 orphan `sponsorship_analysis` row. |
| ⚠️ Tooling | The README command `.venv/bin/pytest` fails with `ModuleNotFoundError: No module named 'backend'`; `.venv/bin/python -m pytest` works. Ruff reports 63 lint findings. Frontend `package.json` pins `"latest"`. |
| ❌ Not built | "Saved views" and "Run history" sidebar links are placeholders. Frontend pagination UI is missing (the API supports it). No deployment; local-only by design. |

Fixing the run-count bug, adding HEJ fixtures, and making runs background tasks would each make a strong follow-up you could add to the resume.

### Authorship note
All 7 commits are attributed to `Vandanp14`. The repo includes `AGENTS.md`, an instruction file for AI coding agents, so parts may have been written with AI assistance. The repository can't confirm which lines you wrote by hand. Before listing this project, make sure you can explain every design decision above in an interview (ranking logic, partial unique indexes, the `COALESCE` upsert, the migration strategy).

### Valuable metrics the repo can't establish — and how to get them
| Metric | How to measure |
|---|---|
| Classifier precision/recall | Hand-label 50–100 saved descriptions (`sqlite3 data/jobs.sqlite3 "select id, normalized_description from jobs where description_status='Complete'"`), then compare to `sponsorship_analysis.status`. |
| Time saved vs. manual review | Time yourself manually reviewing N postings, then compare with one run plus dashboard filtering. |
| Dedup rate at scale | After a full successful HEJ run: `select count(*) from job_search_matches` vs `select count(distinct job_id) from job_search_matches`. |
| HEJ capture success rate | After refreshing the session with `scripts/codegen.sh`, rerun and count `description_status` values. |
| Jobs processed per run / run duration | `select jobs_discovered, completed_at, started_at from scrape_runs` (after fixing the count bug). |
| Real usage outcome | If the tool led to applications or interviews, count jobs with `application_status='Applied'` (currently 0 locally). |
