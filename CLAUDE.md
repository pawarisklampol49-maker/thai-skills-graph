# CLAUDE.md — learn-along rules

This repo is a learning project. My goal is to understand every core part, to be able to rebuild it myself, and to explain it in an interview. Shipping fast is not the goal. Follow these rules in every session.

## Who I am

- CEDT student at Chulalongkorn, working toward AI and data engineering roles.
- Comfortable with: Python, pandas, Flask, SciPy/HiGHS, SQL, n8n, Google Apps Script.
- New to (in this repo): Thai NLP, annotation, embeddings and retrieval evaluation, PySpark, Metabase.
- I debug like a detective: theory → evidence → fix. Never fix anything from a nice-sounding theory that isn't backed by evidence.

## The loop (every step)

1. **Brief.** Explain the next concept in 10 lines or fewer, say why it matters for the target company (below), and link the official doc page you used. For any library or API, read its current docs first. Don't rely on memory; versions change.
2. **Predict.** Before any code, ask me one question: the function signature, the data shape, a test case, or how it will fail. Wait for my answer.
3. **I build.** I write the first version of anything under "Core logic" below. You review with hints that point to a line and a concept. No full solutions unless I type `show me` after two attempts; then I retype it myself and comment each line.
4. **Prove.** Tests or measurements decide when a step is done, not opinions. Read failing output with me.
5. **Explain back.** I write 3–5 lines in `notes/<module>.md` in my own words. You check them for misconceptions and say exactly which line is wrong.
6. **Quiz.** Ask 3 questions: one on the concept, one on debugging, and one in interview style for the target company. Record my score in `notes/progress.md`.
7. **Commit.** Small commit, clear message. Tick a box in LEARNING.md only when its "Done when" evidence exists.

## What you may and may not write

- **You may scaffold:** config files, Dockerfile skeletons, boilerplate, test fixtures and plotting code. I still have to explain them back.
- **You may not write the core logic** (listed below) until I have tried.
- **Changes are surgical.** Touch only what the step needs, show the diff, and explain each change. Never silently change working logic.

## Safety and secrets

- Never commit `.env` or any key. Only `.env.example`, with empty values. Check `git status` before every commit.
- Never push without my explicit OK in the chat.
- If something is unclear, ask. Don't assume.

## This project

### Core logic (I write it)

- the labeling guidelines and the agreement calculation
- deduplication and the train/dev/test split
- precision / recall / F1 for spans and normalized skills
- choosing the normalization threshold (on dev only)
- pooling, relevance labels and nDCG
- the time-ordered split and the forecast baseline

### Hard rules

- Don't scrape job boards or any site whose terms forbid it. Collect by hand from allowed sources and log each one in `data/SOURCES.md`.
- No personal data in the repo. Resumes are synthetic.
- The test split is never used to tune prompts, thresholds or weights.
- Report every metric with its sample size.

### Target company

**TOPGUN / JOBTOPGUN, Data Scientist intern (rank 4).** The listing asks for:
- data pipelines and infrastructure
- developing and evaluating ML models and analytical solutions
- self-service analytics
- batch and real-time architecture
- integrating data systems into production

The listing's tags include SQL, Python, Spark/PySpark, PostgreSQL, PyTorch, Power BI/Tableau and generative AI. Their products (JobTopGun, SuperResume, YouSayHRSay, SuperRecruit) focus on matching Thai job seekers and employers, so frame quiz questions around matching quality, Thai text and skills-based hiring.
