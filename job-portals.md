# Job Portal Integrations - Python Job Automation Pipeline

**Purpose:** Expand discovery beyond Simplify, Vansh, HigherEdJobs and AIR, prioritizing active employer-hosted software engineering, data, IT and research jobs. Designed to complement the Job Qualification & Relevance Scoring Engine guide.

**Research snapshot:** November 2026 conversation. Endpoint availability, pricing and terms can change; examples are integration candidates, not live-tested guarantees.

## 1. Integration priorities

P0 = retain/build first; P1 = high-value expansion; P2 = experimental or secondary; P3 = defer. Rankings are application-specific estimates, not measured coverage benchmarks.

| Rank | Integration | Method | Priority | New coverage | Maintenance |
|---:|---|---|---|---|---|
| 1 | Existing Simplify / Vansh | GitHub JSON | P0 | Baseline | Low |
| 2 | Direct employer career crawler | Sitemap, JSON-LD, HTML, public feeds | P0 | High potential | Medium |
| 3 | HigherEdJobs / AIR | Existing collectors | P0 | Academic and institutional | Medium |
| 4 | Workday | Tenant-specific public career requests | P1 | Large enterprises | Medium |
| 5 | PageUp / PeopleAdmin | Public university listings | P1 | Higher education | Medium |
| 6 | Amazon Jobs | Company-specific public search | P1 | Direct Amazon jobs | Medium |
| 7 | Phenom / Oracle / iCIMS | Provider-specific adapters | P1 | Branded enterprise portals | Medium-high |
| 8 | Greenhouse / Lever / Ashby | Public job-board APIs | P1 | Broad direct ATS coverage | Low |
| 9 | JobSpy | Multi-board scraper | P2 | LinkedIn, Indeed, Glassdoor | High |
| 10 | Google Search discovery | Manual queries or permitted automated access | P2 | Unfamiliar employer portals | High if scraping |
| 11 | Adzuna | Official aggregate API | P2 | Broad search | Low-medium |
| 12 | SmartRecruiters / Workable / Recruitee | Public boards/feeds | P2 | Mid-sized employers | Low-medium |
| 13 | Startup / remote boards | Public feeds or approved scraping | P2 | Niche opportunities | Medium |
| 14 | USAJOBS / GovernmentJobs | API or public listings | P3 | Government jobs | Low-medium |

**Recommendation:** Build a reusable employer crawler and employer registry first. Do not assume that direct postings are less competitive; measure which jobs are missing from existing feeds.

## 2. Existing baseline

- Simplify and Vansh: keep existing GitHub collectors, validate JSON schemas and retain original feed IDs. Do not assume their feeds contain complete job descriptions.
- HigherEdJobs: https://www.higheredjobs.com/
- AIR Job Board: https://www.airweb.org/resources/job-board
- Keep source provenance and compare opportunities across all feeds. Avoid rebuilding functioning collectors.

## 3. Direct employer career portals

### Use case

Discover roles at companies such as United Airlines that may be missing from early-career GitHub lists. Their branded sites may still be powered by third-party ATS technology. Detect the actual platform rather than assuming a site is proprietary.

| Sector | Candidate employers to investigate |
|---|---|
| Airlines | United, Delta, American, Southwest |
| Retail and logistics | Walmart, Target, Costco, UPS |
| Banking and insurance | Capital One, JPMorgan Chase, Progressive |
| Healthcare | Mayo Clinic, Cleveland Clinic, UnitedHealth Group |
| Industrial | Ford, GM, Caterpillar |
| Education and research | SUNY campuses, RIT, Syracuse University, research institutes |

These are discovery targets, not verified coverage gaps or sponsorship-friendly employers.

### United Airlines proof of concept

- Careers: https://careers.united.com/us/en/search-results
- Sitemap candidate: https://careers.united.com/sitemap.xml
- Test whether sitemap URLs lead to individual active job pages. Inspect job-detail JSON-LD and public search responses if sitemap coverage is incomplete.
- Capture job identifier, title, location, full description, actual employer posting date if present, application URL and status.

### Amazon proof of concept

- Careers: https://www.amazon.jobs/en/search
- Observed public endpoint candidate: `https://www.amazon.jobs/en/search.json?offset=0&result_limit=10&sort=recent&base_query=`
- Validate current response, pagination, date format and description/qualification fields before enabling. An observed endpoint is not a guaranteed supported public API.

### Generic crawler strategy

1. Register the verified employer careers domain.
2. Inspect permitted sitemap and public job links.
3. Detect ATS fingerprints from links, metadata and publicly accessible requests.
4. Use a known adapter if available; otherwise extract job URLs from listing pages.
5. Fetch only new or changed job detail pages.
6. Prefer `JobPosting` JSON-LD, then provider-specific data, then HTML extraction.
7. Use Playwright only for necessary permitted JavaScript rendering.
8. Record failure reasons, incomplete results and last successful crawl.

Reference: [Google JobPosting structured data](https://developers.google.com/search/docs/appearance/structured-data/job-posting).

## 4. ATS adapters

Publicly viewable does not necessarily mean a stable or authorized API. Validate each tenant and respect its published access restrictions.

| Provider | Preferred collection method | Notes / starting reference |
|---|---|---|
| Greenhouse | GET public board jobs, optionally `content=true` | [Job Board API](https://developers.greenhouse.io/job-board.html) |
| Lever | Public postings API, `mode=json` | [Postings API](https://github.com/lever/postings-api) |
| Ashby | Public posting API | [Job posting API](https://developers.ashbyhq.com/docs/public-job-posting-api) |
| Workday | Tenant-specific CXS job listing and detail requests | Observed public career-site requests; tenant differences, pagination and relative dates |
| SmartRecruiters | Public posting API | [Developer portal](https://developers.smartrecruiters.com/) |
| Workable | Public employer job site/feed where accessible | Verify endpoint per tenant |
| Recruitee | Public careers offers where accessible | [API documentation](https://docs.recruitee.com/) |
| Oracle Recruiting | Public candidate-experience requests | Tenant configuration differs |
| SAP SuccessFactors | Public listings, sitemaps and job detail metadata | HTML fallback may be necessary |
| iCIMS / Taleo | Public job pages, structured data | Site-specific variation |
| Phenom / Jibe / Eightfold | Public search and detail data | Inspect authorized site requests |
| Personio | XML feed if enabled | [Developer documentation](https://developer.personio.de/) |
| Teamtailor | Public careers / RSS if enabled | [Developer documentation](https://docs.teamtailor.com/) |
| Rippling / BambooHR | Public employer boards | Availability varies; avoid private employer APIs |

### Example public endpoint templates

```text
Greenhouse: https://boards-api.greenhouse.io/v1/boards/{board}/jobs?content=true
Lever:      https://api.lever.co/v0/postings/{site}?mode=json
Ashby:      https://api.ashbyhq.com/posting-api/job-board/{board}
Workday:    https://{tenant}.{host}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs
```

Workday generally uses POST with pagination and filters; detect the real host and site instead of guessing. These examples require integration tests and are not credentials or private recruitment APIs.

## 5. Universities and research institutions

This expands the existing HigherEdJobs and AIR coverage. Prioritize actual institutional career portals for software development, database administration, IT support, institutional research and data analysis.

| System | Collection strategy |
|---|---|
| PeopleAdmin | Public listing pagination and job detail HTML |
| PageUp | Public search/feed requests and detail pages |
| Interfolio | Public position descriptions where permitted |
| Interview Exchange | Public campus listings and job details |
| NEOGOV / GovernmentJobs | Public listings and permitted feeds |
| Workday | Reuse Workday adapter |

Do not assume university postings are automatically OPT-compatible or cap-exempt. Send explicit work authorization constraints to the qualification engine for review.

## 6. Multi-board scraping: JobSpy

Repository: [speedyapply/JobSpy](https://github.com/speedyapply/JobSpy).

```python
from jobspy import scrape_jobs

jobs = scrape_jobs(
    site_name=['linkedin', 'indeed', 'glassdoor'],
    search_term='software engineer',
    location='United States',
    results_wanted=25,
    hours_old=72,
    linkedin_fetch_description=True,
    country_indeed='USA',
)
```

Check the installed version's parameter names and supported providers. JobSpy is unofficial and may return incomplete results, particularly for LinkedIn. Full descriptions, original employer dates and direct application URLs are not guaranteed. Google Jobs support can break when JavaScript or access requirements change.

Use JobSpy only as supplemental discovery. Test manually observed listings against collected results. Do not bypass authentication, CAPTCHAs, rate limits or other access controls.

## 7. Google search and search APIs

Useful for discovering unfamiliar employer sites, not as the definitive source of job dates or descriptions.

```text
site:careers.united.com/us/en/job/ "engineer"
("software engineer" OR "software developer") ("entry level" OR "new grad") -site:linkedin.com -site:indeed.com -site:glassdoor.com
"data analyst" "careers" after:2026-11-01
```

Google's date filter is not proof of the employer's actual publication date. Search indexing can lag. Automated Google result scraping is restricted; use authorized access or manual query testing, and stop on access restrictions. The user's preference is no paid search API initially.

| Optional API | When to consider | Official site |
|---|---|---|
| Serper | Google-style search results benchmark | https://serper.dev/ |
| Brave Search | Independent index / recurring discovery | https://brave.com/search/api/ |
| SerpApi | Structured multi-engine results | https://serpapi.com/ |
| Tavily | Search plus extraction | https://www.tavily.com/ |
| Exa | Semantic discovery | https://exa.ai/ |
| DataForSEO | High-volume search benchmark | https://dataforseo.com/ |

Verify current pricing, access and reuse rights before selecting. Do not build a new integration around Google's retiring Custom Search JSON API: https://developers.google.com/custom-search/v1/overview.

## 8. Other job APIs and niche boards

| Source | Type | Application use case |
|---|---|---|
| [Adzuna](https://developer.adzuna.com/) | Official search API | Broad aggregate discovery; verify full description availability |
| [USAJOBS](https://developer.usajobs.gov/) | Official search API | Government technology roles; many have eligibility restrictions |
| [YC Work at a Startup](https://www.workatastartup.com/) | Startup board | Discover early-stage employers; check permitted access |
| [Wellfound](https://wellfound.com/jobs) | Startup board | Supplemental discovery; access restrictions may apply |
| [HiringCafe](https://hiring.cafe/) | Job discovery board | Coverage comparison; no assumed public API |
| [Remotive](https://remotive.com/api/remote-jobs) | Remote jobs API | Remote-only subset, check usage terms |
| [Arbeitnow](https://www.arbeitnow.com/) | Job board / API | International and remote opportunities; lower US priority |

## 9. Repositories to examine

- [JobSpy](https://github.com/speedyapply/JobSpy): multi-board scraping and normalized records.
- [Job-Postings](https://github.com/Agnikulu/Job-Postings): reported company-specific and ATS collection examples.
- [New-Grad-Jobs](https://github.com/ambicuity/New-Grad-Jobs): reference for ATS board registries and scheduled monitoring.
- [job-board-apis](https://github.com/danielhagever/job-board-apis): reference for observed recruitment endpoint patterns.
- [jobdrop](https://github.com/kbwhodat/jobdrop): additional scraper candidates.

These references were discussed in the prior research. Verify repository existence, license, maintenance and functionality before installing or copying code.

## 10. Python implementation architecture

```text
Existing feeds + discovery sources + employer registry
                     |
                Source adapters
                     |
           Normalize and deduplicate
                     |
          Direct employer enrichment
                     |
        Active status / freshness checks
                     |
       Qualification and relevance engine
                     |
          Resume tailoring / review
```

| Library | Use | Priority |
|---|---|---|
| httpx | HTTP requests, existing JSON APIs and feeds | P0 |
| BeautifulSoup / lxml | HTML and XML parsing | P0 |
| extruct | JSON-LD extraction | P0 |
| Pydantic | Shared job schema | P0 |
| SQLite | Persistence and unique indexes | P0 |
| Playwright | Permitted dynamic-page fallback | P1 |
| APScheduler | Recurring jobs | P1 |
| Scrapy | Larger multi-site crawling | P2 |

```bash
pip install httpx beautifulsoup4 lxml extruct pydantic
# optional as needed
pip install playwright apscheduler scrapy
```

### Suggested source interface

```python
from typing import Protocol, Iterable

class JobSource(Protocol):
    def discover(self) -> Iterable[dict]: ...
    def enrich(self, job: dict) -> dict: ...
```

Each adapter owns pagination, data mapping and source-specific failure handling. Do not tie the resume-tailoring module to specific source formats.

### Employer registry example

```yaml
employers:
  - name: United Airlines
    careers_url: https://careers.united.com/us/en/search-results
    sitemap_url: https://careers.united.com/sitemap.xml
    adapter: auto_detect
    polling_hours: 6
    enabled: false # enable after validation
  - name: Amazon
    careers_url: https://www.amazon.jobs/en/search
    adapter: amazon
    polling_hours: 6
    enabled: false
```

## 11. Shared job data contract

```json
{
  "job_id": "employer:example123",
  "provider_job_id": "example123",
  "company": "Example Employer",
  "title": "Software Engineer I",
  "location": "United States",
  "description": "Full employer job description",
  "job_url": "https://example.com/careers/example123",
  "apply_url": null,
  "source_type": "direct_employer",
  "sources": ["company_registry"],
  "posted_at": null,
  "posted_at_precision": "unknown",
  "first_seen_at": "2026-11-15T12:00:00Z",
  "last_seen_at": "2026-11-15T12:00:00Z",
  "description_hash": null,
  "status": "active",
  "description_complete": true,
  "discovery_method": "sitemap"
}
```

Store timestamps in UTC, retain the source's raw date and precision, and never substitute first-seen time for publication time. Track last successful observation separately from collector failure. A job disappearing from a failed scrape is not evidence of closure.

### Deduplication

1. Exact provider and job ID.
2. Canonical URL, with safe removal of tracking parameters only.
3. Employer requisition ID across sources.
4. Company/title/location similarity plus description checks; review ambiguous matches.
5. Preserve source provenance and prefer the employer description when available.

## 12. Scheduling, reliability and access

- Start with 10–20 high-priority employers. Use adjustable polling intervals; only increase frequency where permitted and justified by freshness measurements.
- Cache descriptions and use conditional requests where supported.
- Respect site terms, robots directives and documented limits. Back off on 429/503 and stop on explicit access denial. Do not bypass blocks.
- Track pagination completeness, retries, error categories and last successful run.
- Do not mark missing jobs closed until confirmed through successful observations or explicit closure signals.
- Treat fetched content as untrusted text, especially if later passed to an LLM. Do not execute embedded instructions. Restrict URL fetches to permitted public domains and block internal/private-network destinations.

## 13. Evaluation and rollout

| Metric | Definition |
|---|---|
| Incremental relevant jobs | Active jobs from new source not in baseline, after filtering |
| Direct URL coverage | Fraction with verified employer job URLs |
| Description completeness | Fraction with usable full descriptions |
| Posting date availability | Fraction with employer-supplied publication dates |
| Discovery latency | First seen minus employer publication time when precise enough |
| Source success rate | Complete successful collection runs / attempted runs |
| Duplicate rate | Fraction matching existing canonical jobs |
| Cost per useful job | API/compute cost divided by incremental qualifying active jobs |

### Implementation order

1. **Week 1:** Build common schema, source registry, generic JSON-LD extractor and source-health metrics. Test United and Amazon proof of concepts.
2. **Week 2:** Add Workday and selected university adapters; retain the existing feeds. Test 20–30 employers.
3. **Week 3:** Add JobSpy as an experimental source, and evaluate whether search discovery adds unique active jobs.
4. **Week 4:** Expand only the ATS and employer integrations that produce valuable incremental coverage. Connect normalized output to the qualification scoring guide.

**Acceptance criteria:** Each enabled adapter must have tests for pagination, missing dates, partial descriptions, duplicate detection, closed jobs, and failure handling. No automatic rejection based on missing data. No claim of universal coverage or lower competition without evidence.

**Core principle:** Optimize for fresh, eligible, unique opportunities with complete descriptions, not raw scraping volume.
