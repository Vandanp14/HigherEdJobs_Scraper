# Job Qualification & Relevance Scoring Engine

**Implementation guide for the Python job automation pipeline**  
**Status:** Proposed architecture and prioritized integrations  
**Last updated:** November 14, 2026

## 1. Purpose and use case

Build an explainable, local-first scoring engine that takes job postings collected from Simplify, Vansh, HigherEdJobs, AIR, Google-based discovery, JobSpy, ATS feeds, and direct employer career pages, then determines:

1. **Eligibility:** Is the candidate allowed and practically able to apply, based on explicit job requirements?
2. **Qualification:** How well does the candidate's verified experience meet the role's mandatory and preferred requirements?
3. **Relevance:** How well does the job align with the candidate's target role, location, technology interests, and career goals?
4. **Priority:** Is this job worth tailoring a resume and applying to now?

**Primary outcome:** A ranked queue of *new, active, appropriate* jobs with evidence-backed reasons, not an ungrounded “AI fit percentage.”

### Target scenario

A new-grad software engineering candidate has a CS degree and internship/project experience involving backend APIs, PostgreSQL, automated tests, and messaging systems. A job requires REST APIs, relational databases, tests, and Java/Spring. The engine should identify strong matches for the first three, explicitly flag missing Java/Spring experience if absent from the candidate's record, and avoid treating general backend experience as proof of Java proficiency.

### Non-goals

- Predicting the probability of receiving an offer from a similarity score.
- Automatically inventing qualifications or changing the master resume.
- Treating every missing keyword as disqualifying.
- Treating “authorized to work” as automatically excluding OPT; job language can be ambiguous.
- Relying on the model's subjective score without auditable evidence.

---

## 2. Recommended stack: ranked for this application

**Ranking key:** P0 = implement first; P1 = next after the baseline; P2 = optional / scale-driven; P3 = defer until real training data exists. Rankings reflect *value for this application*, not a universal quality ranking.

| Rank | Tool / algorithm | Priority | Specific use case | Why it belongs | Caveat |
|---:|---|---|---|---|---|
| 1 | **Pydantic** | P0 | Validate normalized jobs, candidate profile, extracted requirements and score results | Prevents inconsistent input and silent schema errors | Does not extract or score anything itself |
| 2 | **Deterministic Python rules + regex** | P0 | Citizenship, clearance, work authorization, explicit degrees, years-of-experience phrases | Explainable, predictable, cheap | Must preserve context and use `needs_review` for ambiguity |
| 3 | **RapidFuzz + curated aliases** | P0 | Normalize `Postgres` → `PostgreSQL`, titles, technology spelling variants | Fast and local; reduces false misses | Similar text is not proof of equivalent skill |
| 4 | **spaCy** | P0 | Sentence splitting, noun phrases, contextual requirement extraction | Mature NLP tooling and good preprocessing | Generic NER will not automatically recognize all skills or distinguish required/preferred |
| 5 | **scikit-learn TF-IDF baseline** | P0 | Transparent lexical matching and initial ranking | Fast, inspectable benchmark for future models | Weak on synonyms and transferable skills |
| 6 | **Sentence Transformers + BAAI/bge-small-en-v1.5** | P1 | Match each job requirement against specific resume/project evidence | Compact local semantic retrieval | Cosine similarity does not equal qualification; benchmark against TF-IDF |
| 7 | **CrossEncoder: cross-encoder/ms-marco-MiniLM-L-6-v2** | P1 | Rerank the strongest evidence/requirement pairs | Reads both texts jointly; useful for nuance | More CPU cost; trained for retrieval, not validated qualification judgments |
| 8 | **ESCO skills taxonomy** | P1 | Standardize job skills, alternative names and related occupations | Reduces ad hoc aliases, supports skill graph | Broad taxonomy; verify relevance to US tech roles |
| 9 | **O*NET** | P1 | Occupation-family mapping and US-specific occupation context | Useful for job-title normalization | Occupation averages are not evidence of individual job requirements |
| 10 | **Dedicated skill extractor** (e.g., `dreamjobs-tech/skill-extractor`) | P1 / experimental | Identify technical skill mentions from job descriptions and resumes | Can accelerate skill tagging | Benchmark on your jobs; confirm license, maintenance and compatibility |
| 11 | **FAISS** | P2 | Similarity search against a large historical jobs / requirement corpus | Useful when brute-force comparison becomes slow | Unnecessary for hundreds or a few thousand jobs |
| 12 | **LightGBM LambdaMART (`lambdarank`)** | P3 | Learn a personal job ranking from human relevance labels and feedback | Strong ranking method when labeled data exists | Avoid training on tiny datasets or equating interviews with unbiased labels |

**Minimal recommended starting set:** `pydantic`, `rapidfuzz`, `spacy`, `scikit-learn`. Add `sentence-transformers` after a working rules-and-TF-IDF baseline. Add a cross-encoder only when evaluation shows a worthwhile improvement.

### Model choices and tradeoffs

| Candidate model | Role | Reason to test | Decision |
|---|---|---|---|
| `sentence-transformers/all-MiniLM-L6-v2` | Embedding baseline | Small and fast | Benchmark baseline |
| `BAAI/bge-small-en-v1.5` | Embedding retrieval | Compact 384-dimension embeddings; suitable for local use | **Preferred first semantic candidate** |
| `cross-encoder/ms-marco-MiniLM-L-6-v2` | Pairwise reranking | Small second-stage reranker | **First reranker to test** |
| `BAAI/bge-reranker-v2-m3` | Heavier reranking | Potentially stronger on difficult pairs | Defer until measured need |
| General-purpose local LLM | Requirement classification and explanations | Better handling of complex language or exceptions | Optional fallback for ambiguous jobs, never source of truth |

**Do not combine raw model scores as if they shared a calibrated 0–100 scale.** They are trained for different objectives. Normalize and calibrate on a labeled evaluation set before setting thresholds.

---

## 3. End-to-end pipeline

```text
Sources: Simplify / Vansh / HigherEdJobs / AIR / Google discovery
         / JobSpy / direct employer pages / ATS feeds
                       |
                       v
            Job normalization (Pydantic)
                       |
                       v
            Deduplication + status check
                       |
                       v
      Description and requirement extraction
              spaCy + rules + aliases
                       |
                       v
      Hard eligibility classification
       eligible / ineligible / needs_review
                       |
                       v
      Required/preferred skills and constraints
                       |
                       v
      Candidate evidence matching
         RapidFuzz + TF-IDF baseline
                       |
             [P1: BGE embeddings]
                       |
         [P1: cross-encoder rerank]
                       |
                       v
       Qualification + relevance scores
                       |
                       v
        Freshness + effort + confidence
                       |
                       v
       Prioritized application queue
           apply / review / skip
                       |
                       v
       Resume tailoring + user review
                       |
                       v
       Feedback / evaluation / tuning
```

### Stage-by-stage integration

| Stage | Input | Output | Component |
|---|---|---|---|
| Normalize | Raw posting data | Typed `JobPosting` | Pydantic |
| Deduplicate | Job ID, employer, title, URL | Canonical job and sources | Exact keys + title/company fuzzy matching |
| Extract requirements | Full job description | Requirement sentences and labels | spaCy + patterns; optional skill extractor |
| Normalize skills | Extracted skill terms | Canonical skill IDs | RapidFuzz + alias dictionary / ESCO |
| Check eligibility | Explicit constraints + candidate profile | Tri-state outcome + quotes | Deterministic rules + review fallback |
| Evidence retrieval | Requirements + candidate experience blocks | Top matching evidence snippets | TF-IDF, later embeddings |
| Evidence reranking | Top requirement/evidence pairs | Better ordering / pair scores | CrossEncoder |
| Compute scores | Requirement matches, role preferences | Component scores + confidence | Transparent scoring functions |
| Prioritize | Component scores, freshness, effort | Queue position + decision | Rules + weighted ranking |
| Learn from feedback | Reviewed rankings and outcomes | Tuned weights / ranking model | Manual tuning; later LightGBM |

---

## 4. Hard eligibility: before any weighted score

Use a tri-state status, with requirement excerpts as evidence:

| Signal | Suggested result | Notes |
|---|---|---|
| Explicit US-citizenship-only requirement | `ineligible`, if candidate lacks citizenship | Check mandatory wording; don't infer from industry alone |
| Mandatory active clearance not held | `ineligible`, if non-waivable | Distinguish eligibility to obtain from active clearance requirement |
| Explicit “no OPT”, “no F-1”, or authorization condition incompatible with candidate status | `ineligible` if unambiguous | Preserve original text for review |
| “Must be authorized to work in US” | `needs_review` if authorization context is incomplete | This alone does not exclude OPT |
| “No visa sponsorship” | `needs_review` pending employer wording and candidate timing | Current work authorization and future sponsorship are distinct questions |
| Required PhD, specialized license, or mandatory professional experience clearly absent | Usually `ineligible` or `needs_review` | Check whether equivalents are allowed |
| No relevant restrictions found | `eligible` **provisionally** | Means no disqualifier detected, not guaranteed acceptance |

**Design rule:** Never let a high semantic match override an explicit disqualifying requirement. Never infer actual immigration eligibility solely from a model guess. Store `source_quote`, `rule_id`, and `confidence` for every determination.

---

## 5. Qualification scoring: requirement-to-evidence matching

### Candidate profile as the source of truth

Represent qualifications as **verified evidence blocks**, rather than one long resume string:

```json
{
  "evidence_id": "internship_backend_01",
  "type": "internship",
  "summary": "Implemented backend features using Elixir/Phoenix, PostgreSQL/Ecto and automated ExUnit tests",
  "skills": ["Elixir", "Phoenix", "PostgreSQL", "Ecto", "ExUnit"],
  "source": "master_resume",
  "verified": true
}
```

Also include degree, expected graduation date, projects, work authorization details **only when user-provided and stored securely**, target roles, target locations, and constraints.

### Requirement schema

```json
{
  "requirement_id": "req_03",
  "text": "Experience building REST APIs",
  "category": "technical_skill",
  "importance": "required",
  "normalized_skills": ["REST API"],
  "source_section": "Basic Qualifications"
}
```

### Match outcomes

| Match class | Meaning | Example |
|---|---|---|
| `direct` | Explicitly demonstrated | PostgreSQL requirement + PostgreSQL project evidence |
| `transferable` | Related experience, with a stated gap | Phoenix API experience for a generic backend APIs role |
| `insufficient_evidence` | Potentially relevant, not enough to verify | General Python coursework for production Python experience |
| `missing` | No supporting evidence identified | Mandatory Java/Spring role with no Java/Spring evidence |

A matching model should **retrieve evidence**; separate logic, with human-review fallback, decides whether that evidence satisfies the requirement.

### Initial scoring formula (heuristic, not calibrated)

Start with component scores on 0–100 scales:

```text
Qualification = 70% required-requirement coverage
              + 20% preferred-requirement coverage
              + 10% education / experience fit

Relevance     = 50% target role-family fit
              + 25% preferred skills / domain fit
              + 25% location / work-arrangement fit

Priority      = 45% Qualification
              + 35% Relevance
              + 20% Application timing / effort
```

**Guardrails:**

- `ineligible` → `skip` regardless of score.
- `needs_review` → `review`, not automatic reject or automatic apply.
- Mandatory missing requirement → flag prominently; apply a qualification ceiling or require manual review, depending on actual wording.
- Low-description-quality jobs → lower **confidence**, rather than automatically assuming missing skills.
- Do not interpret the priority score as a probability of getting hired.

Treat these weights as a **baseline hypothesis** to be tested, not a scientifically established formula.

---

## 6. Recommended decision output

```json
{
  "job_id": "employer:123456",
  "eligibility": {
    "status": "needs_review",
    "reasons": [
      {
        "rule": "future_sponsorship_unclear",
        "quote": "Applicants must be authorized to work in the United States"
      }
    ]
  },
  "scores": {
    "qualification": 82,
    "relevance": 90,
    "application_timing": 76,
    "priority": 84
  },
  "confidence": "medium",
  "matched_requirements": [
    {
      "requirement_id": "req_03",
      "match_type": "direct",
      "evidence_id": "internship_backend_01"
    }
  ],
  "gaps": [
    {
      "requirement": "Java/Spring Boot",
      "importance": "required",
      "match_type": "missing"
    }
  ],
  "recommended_action": "review"
}
```

The scores are illustrative. Production values should be computed by versioned scoring code with the supporting features saved for audit.

---

## 7. Implementation roadmap

### Phase 0: Define success and build a test set

- Assemble **100–200 real, varied job descriptions** from your pipeline.
- Label each job manually: `apply`, `review`, or `skip`.
- Label a subset of requirement/evidence pairs as direct, transferable, insufficient or missing.
- Record whether an explicit restriction should trigger an eligibility block.
- Keep a separate held-out test set so tuning does not contaminate evaluation.

**Deliverable:** A small gold-standard evaluation dataset.

### Phase 1: Reliable rules-based MVP (P0)

1. Create typed Pydantic models for job, requirement, evidence, and evaluation result.
2. Split descriptions into requirements with spaCy and rule-based section detection.
3. Normalize technical skills with RapidFuzz and aliases.
4. Build tri-state eligibility checks with exact supporting quotes.
5. Match requirements to evidence with TF-IDF and curated exact skill matching.
6. Return transparent component scores, gaps and explanations.

**Deliverable:** No paid APIs, deterministic behavior, understandable output.

### Phase 2: Better semantic matching (P1)

1. Add BGE Small and embed **individual candidate evidence blocks and individual requirements**.
2. Retrieve top 3–5 evidence blocks per requirement.
3. Rerank those pairs with the MiniLM cross-encoder.
4. Compare semantic results against the Phase 1 baseline on the held-out labels.
5. Add ESCO/O*NET terminology only where it helps real errors.

**Deliverable:** Stronger handling of synonyms and transferable experience, with measured gains.

### Phase 3: Application workflow integration

1. Persist score, scorer version, input hashes, and evidence references in SQLite.
2. Re-score only when a job description, candidate profile, or scorer version changes.
3. Present three queues: **Apply**, **Needs review**, **Skip**.
4. Send only reviewed/approved jobs to resume tailoring.
5. Keep a human confirmation step before submitting applications.

**Deliverable:** Practical end-to-end prioritization, without losing auditability.

### Phase 4: Personalization (P3)

1. Capture user judgments: saved, dismissed, applied, interview, offer, and reason for skipping.
2. Periodically assess whether preferences are shifting by role, sector, location, or tech stack.
3. Once there are enough **independently rated job examples**, test LightGBM LambdaMART against the fixed-weight baseline.
4. Monitor whether the learned model improves ordering on held-out judgments.

**Deliverable:** Personalized ranking only when sufficient feedback justifies it.

---

## 8. Evaluation metrics

Do not optimize only for a high average similarity score.

| Metric | Why it matters | When |
|---|---|---|
| **False-negative eligibility rate** | Avoid incorrectly rejecting suitable roles | Every iteration |
| **False-positive eligibility rate** | Avoid wasting time on explicitly incompatible jobs | Every iteration |
| Requirement extraction precision/recall | Understand missed or invented requirements | Phase 1 |
| Direct/transferable/missing match F1 | Check evidence classification quality | Phase 1–2 |
| Precision@10 | How many top jobs actually deserve attention | Phase 1–4 |
| NDCG@10 | Whether better-fit jobs appear higher | Phase 2–4 |
| Human agreement | Whether explanations and decisions match manual review | Every iteration |
| Median processing time per job | Keep local scoring practical | Every iteration |
| Cost per useful new application | Assess end-to-end value | Operational |

**Critical:** Compare lexical-only, embedding-only, and hybrid approaches on the *same held-out dataset*. Keep the simplest model that performs adequately.

---

## 9. Suggested Python project layout

```text
job-pipeline/
├── collectors/                 # Existing scrapers and feeds
├── models/
│   ├── job.py                 # Pydantic job model
│   ├── candidate.py           # Candidate evidence and preferences
│   └── score.py               # Scoring result schema
├── matching/
│   ├── requirements.py        # spaCy + rules
│   ├── skill_normalizer.py    # RapidFuzz + aliases
│   ├── eligibility.py         # Hard constraints and review states
│   ├── lexical.py             # TF-IDF baseline
│   ├── embeddings.py          # Sentence Transformers (P1)
│   ├── rerank.py              # CrossEncoder (P1)
│   ├── scorer.py              # Transparent score combination
│   └── explanations.py        # Evidence and gap reporting
├── evaluation/
│   ├── labeled_jobs.jsonl
│   └── benchmark.py
├── storage/
│   └── jobs.db
└── main.py
```

**MVP installation**

```bash
pip install pydantic rapidfuzz spacy scikit-learn
```

**Phase 2 installation**

```bash
pip install sentence-transformers
```

Optional later:

```bash
pip install lightgbm faiss-cpu
```

Version-pin dependencies once the first working prototype passes tests.

---

## 10. Important implementation decisions

1. **Scoring unit:** Individual requirement vs. individual evidence item, not whole resume vs. whole job description.
2. **Truth source:** Verified candidate profile, not AI-generated resume claims.
3. **Eligibility:** Explicit gate with an `unknown/needs_review` state; do not infer immigration restrictions from vague wording.
4. **Two-stage retrieval:** Cheap lexical/exact matching first; semantic models only when helpful.
5. **Explainability:** Every important match and rejection must point to the requirement sentence and candidate evidence.
6. **Missing data:** Separate `unknown` from `not qualified`.
7. **Cost control:** Cache normalized requirements and embeddings by content hash.
8. **Performance:** Use FAISS only after simple array/vector similarity becomes a bottleneck.
9. **Learning:** Don't train a personalized ranker until you have enough trustworthy labels.
10. **Privacy:** Keep sensitive authorization details out of logs and model prompts wherever possible.

---

## 11. Links and references

**Core libraries**

- [Pydantic](https://docs.pydantic.dev/)
- [spaCy](https://spacy.io/usage)
- [RapidFuzz](https://github.com/rapidfuzz/RapidFuzz)
- [scikit-learn](https://scikit-learn.org/stable/)
- [Sentence Transformers](https://www.sbert.net/)
- [FAISS](https://github.com/facebookresearch/faiss)
- [LightGBM ranking](https://lightgbm.readthedocs.io/)

**Models**

- [BGE Small English v1.5](https://huggingface.co/BAAI/bge-small-en-v1.5)
- [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [MS MARCO MiniLM Cross-Encoder](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L-6-v2)
- [BGE Reranker v2 M3](https://huggingface.co/BAAI/bge-reranker-v2-m3)

**Skills / occupation resources**

- [ESCO](https://esco.ec.europa.eu/)
- [O*NET Web Services](https://services.onetcenter.org/)
- [dreamjobs-tech skill-extractor](https://github.com/dreamjobs-tech/skill-extractor)
- [SkillNER](https://github.com/AnasAito/SkillNER)

> **Implementation note:** Before installing third-party skill extraction packages or relying on specific model outputs, check current licensing, maintenance and compatibility. Benchmarks reported by model authors do not establish calibrated job-qualification accuracy on your own dataset.

