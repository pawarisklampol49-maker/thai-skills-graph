# Learning path: Thai Skills Graph

**Target role**
- **TOPGUN (JOBTOPGUN), Data Scientist intern (rank 4):**
  - build and optimize data pipelines and infrastructure
  - develop and evaluate machine learning models and analytical solutions
  - self-service analytics for stakeholders
  - efficient architecture for batch and real-time processing
  - integrate data systems into production
- Their products are JobTopGun, SuperResume, YouSayHRSay and SuperRecruit.
- Also useful for **C.J. Express (rank 3):** the PySpark batch layer in Module 7.

**Time:** about 65 hours in total (rough estimate). The first useful demo is Modules 0–4 (about 36 hours).

**Every module runs the same loop** (details in [CLAUDE.md](CLAUDE.md)): brief → predict → I build → prove → explain back → quiz → commit.
Tick a box only when its "Done when" evidence exists.

---

## Module 0 · Data ethics and setup (≈3 h)

**Goal:** know where every row comes from and why you're allowed to use it.

**Build**
- [ ] `data/SOURCES.md`: every source with its URL, its terms/robots.txt status, and what you take from it.
  - No job boards whose terms forbid copying.
  - Employers' own career pages and public government sources are fine if their terms allow it.
- [ ] Personal-data rule: strip names, phone numbers and emails from postings before saving the cleaned copy. Resumes are synthetic.
- [ ] Python environment with PyThaiNLP, plus Label Studio running in Docker.

**Done when:** you can say, for any row, where it came from and why you're allowed to keep it.

---

## Module 1 · Collect 300 postings (≈8 h)

**Goal:** a small, clean, honest dataset.

**Build**
- [ ] 300 postings across about 6 job families: data/IT, warehouse/logistics, sales, accounting, customer service, manufacturing.
- [ ] Fields: `id`, `source_url`, `collected_at`, `company`, `title`, `location`, `salary` (if shown), `text`, `language` (th / en / mixed).
- [ ] Remove near-duplicates (shingles + Jaccard similarity, or MinHash).
- [ ] Split now: 60/20/20 train/dev/test, stratified by job family. **The test set is never used for tuning.**

**Done when:** 300 rows pass the personal-data check, and the splits are frozen in a committed file.

**You write:** the dedup and the split.

---

## Module 2 · Thai text processing (≈5 h)

**Goal:** turn messy Thai and English ad text into clean units you can label and extract from.

**Learn:**
- Unicode normalization (NFC); Thai digits vs Arabic digits.
- Word tokenization with PyThaiNLP `newmm` (dictionary-based maximum matching; the default engine), and a custom dictionary for tech terms.
- Detecting code-switching (runs of Thai script vs Latin script).
- Splitting requirement lists into separate items.

**Build**
- [ ] A `normalize()` → `tokenize()` → `split_requirements()` pipeline, with tests on 30 hand-picked sentences.

**Done when:** you have a before/after list of tokenization errors on those 30 sentences, with and without the custom dictionary.

**Docs:** https://pythainlp.github.io/docs/5.0/api/tokenize.html

---

## Module 3 · Gold labels (≈12 h)

**Goal:** ground truth that you can defend.

**Learn:** writing annotation guidelines; span labeling; agreement measures (span F1, Cohen's kappa).

**Build**
- [ ] `labeling/GUIDELINES.md` defines:
  - what counts as a skill
  - hard skill vs soft skill vs tool
  - required vs preferred
  - how to label years of experience and education
- [ ] A Label Studio NER project with the labels `SKILL`, `TOOL`, `SOFT_SKILL`, `YEARS_EXP`, `EDUCATION`, plus a required/preferred attribute.
- [ ] Label all 300 ads.
- [ ] One week later, re-label 30 ads without looking at your first labels, and compute your intra-annotator agreement.

**Done when:** you have guidelines v2 (after resolving your disagreements with yourself) and an agreement number.

**You write:** the guidelines and the agreement calculation.

**Docs:** https://labelstud.io/guide/export

---

## Module 4 · Skill extraction (≈8 h)

**Goal:** three extractors, one honest comparison.

**Build**
- [ ] Baseline: a dictionary matcher built from ESCO labels plus your Thai alias table.
- [ ] LLM extractor: Typhoon (free, OpenAI-compatible API) with a JSON-schema output. Tune prompts on dev only.
- [ ] Hybrid: the dictionary first, then the LLM for whatever remains.
- [ ] Evaluate on test: precision / recall / F1, both exact and partial span match.
- [ ] Error analysis by category: Thai-only phrasing, code-switched text, implicit skills.

**Done when:** you have an F1 table for the 3 methods, plus 10 annotated errors.

**Interview (JOBTOPGUN):** "Your F1 is 0.71. Which errors would you fix first, and why?"

**Docs:** https://opentyphoon.ai

---

## Module 5 · Normalize to a shared taxonomy (≈6 h)

**Goal:** make "ทำงานเป็นทีม" and "teamwork" the same skill.

**Learn:** the ESCO skills pillar (CSV download); multilingual embeddings (BGE-M3 handles 100+ languages, up to 8,192 tokens); nearest-neighbour search; choosing a threshold on dev.

**Build**
- [ ] Load ESCO skills (English labels) and build the Thai alias → ESCO table.
- [ ] Embed with BGE-M3 and find the nearest ESCO skill above a threshold; anything below goes into an "unmapped" bucket.
- [ ] Label 200 mappings by hand. Report accuracy@1 and @5 on test, with the threshold chosen on dev.

**Done when:** you have the mapping accuracy plus a list of the top unmapped Thai skills (that list is a finding in itself).

**Docs:** https://esco.ec.europa.eu/en/use-esco/download · https://huggingface.co/BAAI/bge-m3

---

## Module 6 · Matching and ranking evaluation (≈8 h)

**Goal:** prove that matching works without click data.

**Learn:** pooling (as in TREC evaluations), graded relevance, nDCG and P@k, explainable scores.

**Build**
- [ ] 60 synthetic resumes: 6 job families × 10 personas, mixed seniority, some in Thai, some in English.
- [ ] Three matchers:
  - keyword overlap (BM25)
  - embedding similarity
  - skill-graph overlap, weighted so required skills count more than preferred ones and years of experience matter
- [ ] For 30 jobs, pool the top 10 from each method and label relevance 0–2 (about 450 judgments).
- [ ] Report nDCG@10 and P@5 for each method, and show matched/missing skills for every pair.

**Done when:** you have the table of methods × metrics, plus 3 example explanations.

**You write:** the pooling, the nDCG code and the weighting.

**Interview (JOBTOPGUN):** "How would you evaluate a matching model before you have any click data?"

---

## Module 7 · Pipeline and self-service analytics (≈8 h)

**Goal:** the batch, real-time and dashboard parts of the listing.

**Build**
- [ ] A PySpark job (local mode): postings → skills → aggregates, written to Parquet and Postgres.
- [ ] A small real-time path: drop a new posting into `inbox/` → extraction → index update in under a minute.
- [ ] A Metabase dashboard on Postgres:
  - top skills by job family
  - skill co-occurrence
  - Thai vs English share
  - salary ranges where posted, always with the sample size shown

**Done when:** a non-technical friend can answer 3 questions from the dashboard without your help.

**Interview (JOBTOPGUN):** "When would you choose batch over real-time for this pipeline?"

---

## Module 8 · Labour-demand forecast on open data (≈4 h)

**Goal:** forecasting with no leakage.

**Build**
- [ ] Find a monthly Ministry of Labour series on data.go.th with at least 36 months of data. Write down why you picked it.
- [ ] Time-ordered split. Compare a seasonal-naive baseline with one model, using MAE and MAPE.
- [ ] A leakage checklist: no future data in features, no tuning on the test period.

**Done when:** your model beats the baseline (or you've explained why it doesn't), with errors on the test period.

---

## Module 9 · Write-up (≈3 h)

- [ ] README: final tables, method, limitations (one annotator, 300 ads, synthetic resumes).
- [ ] A one-page summary for interviews.
- [ ] Update the resume bullet with real numbers.
