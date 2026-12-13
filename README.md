# Thai Skills Graph

Skills-based matching for Thai job seekers.
It extracts skills from Thai and English job ads, maps them to a shared skill taxonomy, and measures matching quality against a hand-labeled gold set.

> **Status:** in progress. The design and learning path are done; the build starts March 2027. Numbers appear only after evaluation on the held-out test split.

## Why this exists

- Hiring is moving toward skills rather than job titles, and Thai job ads mix languages ("มีประสบการณ์ Python 2 ปีขึ้นไป").
- Thai has no spaces between words. Skills hide inside long requirement sentences, and the same skill can appear in Thai, English or transliterated form.
- Most matching demos never measure quality. This one labels data first, then reports precision, recall, F1 and nDCG.

## What it measures

| Question | Metric |
|---|---|
| Can we find the skills in an ad? | span-level precision / recall / F1 against gold labels (300 ads) |
| Do Thai and English mentions land on the same skill? | mapping accuracy@1 and @5 to ESCO skills |
| Are the best candidates ranked first? | nDCG@10 and P@5 vs a keyword baseline (pooled relevance labels) |
| Can a non-technical user explore it? | self-service dashboard |
| How is labour demand moving? | monthly forecast on Ministry of Labour open data vs a seasonal-naive baseline |

## Architecture

```
 job ads (hand-collected, 300)     synthetic resumes (60)        ESCO skills (CSV)
            │                               │                           │
            ▼                               ▼                           │
   Thai text processing: normalize → PyThaiNLP tokenize → code-switch detection
            │                                                           │
            ▼                                                           ▼
   skill extraction: dictionary → LLM (Typhoon, JSON) → hybrid    Thai alias table
            │                                                           │
            └────────► normalization: BGE-M3 embeddings → nearest ESCO skill ◄┘
                                        │
             ┌──────────────────────────┼───────────────────────────┐
             ▼                          ▼                           ▼
   matching + "why matched"     PySpark batch aggregates     streaming: new ad → index < 1 min
             │                          │
             ▼                          ▼
   evaluation (F1, nDCG)        Postgres → Metabase dashboard
```

## Data and ethics

- No scraping of job boards, or of any site whose terms forbid it. Ads are collected by hand from employers' own career pages and public government sources. Every record keeps its URL and collection date (`data/SOURCES.md`).
- Personal data (names, phone numbers, emails) is removed before anything is committed. Resumes are synthetic personas, not real people.
- The test split is held out: it is never used to tune prompts or thresholds.
- ESCO is free to download and reuse. It has no Thai labels, so the Thai alias table is part of this project's contribution.

## Results

| Method | Extraction F1 | Mapping acc@1 | nDCG@10 | P@5 |
|---|---|---|---|---|
| _not evaluated yet_ | | | | |

## Layout (planned)

```
data/         SOURCES.md, cleaned postings (raw files stay local), splits
labeling/     labeling guidelines, Label Studio config, agreement report
extract/      dictionary, LLM and hybrid extractors
normalize/    ESCO loading, Thai alias table, embedding index
match/        matchers, explanations, relevance labels, evaluation
pipeline/     PySpark batch job, streaming inbox, Postgres loaders
forecast/     labour-demand forecast on open data
notes/        explain-back notes per module (learn-along)
```

## How this is built

Learn-along: I write the core logic myself. An AI tutor explains, asks, reviews and quizzes, but does not write the core modules for me.
Rules: [CLAUDE.md](CLAUDE.md). Path: [LEARNING.md](LEARNING.md).

## Run it

Instructions are added module by module as the code lands.
