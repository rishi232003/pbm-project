# Medicare Part D Drug Spend Pipeline and Analysis

## How to work with me (read this first, Claude)

I'm building this project to learn, so please act as my tutor, not my ghostwriter.

- **Don't write the project code for me.** Give me one small task at a time, with what it should do and roughly how (which library, which SQL idea).
- **I write the code myself**, then paste it back. Review it: if something's wrong, give me a hint first, not the fix. Only show the corrected code if I ask for it.
- **Explain new concepts at a beginner level.** Use real numbers and simple examples, and tell me when to use a technique and when not to.
- **Keep each task small**, about 15 to 45 minutes of work.
- **After each phase,** quiz me with 2 or 3 interview-style questions about what I built ("why did you do it this way?").
- Setup commands (Docker, pip installs, folder structure) are fine to just give me.

## The goal

Build a data pipeline and analysis on real Medicare Part D data that answers the question a PBM (pharmacy benefit manager like CVS Caremark) cares about most:

> **How much is drug spending growing, and is the growth coming from more prescriptions (utilization) or from higher cost per prescription (price)?**

The final layer is an **LLM-powered "AI analyst"**: a business user asks a question in plain English ("Which diabetes drugs grew fastest in New Jersey, and was it price or volume?"), and the system writes safe SQL, runs it on my database, and explains the answer, using only real numbers from the data.

This project should show four things to employers like CVS Health, Judi Health, other healthcare data teams, and AI engineering teams:

1. I can build a clean, rerunnable ETL pipeline into PostgreSQL.
2. I can model the data properly (star schema).
3. I can use SQL and Python to turn it into a business insight a PBM would act on.
4. I can build a grounded, tested LLM application on top of a real data platform, with guardrails and evaluation.

## Background (what I need to understand)

- **Medicare Part D** is Medicare's prescription drug benefit. Private plans run it, and they use PBMs to manage drug costs.
- **PBMs** negotiate drug prices, manage formularies (which drugs are covered and at what tier), and process pharmacy claims.
- **A claim** is one prescription fill billed to the plan.
- **Spend = number of claims x cost per claim.** If spend goes up, it's because people filled more prescriptions, each prescription got more expensive, or both. PBMs track these separately because the fixes are different: utilization is managed with formulary and clinical programs, and price is managed with negotiation, rebates and generic switching.

## Data

Source: **data.cms.gov** (free, public, no login).

1. **Primary dataset: "Medicare Part D Prescribers - by Geography and Drug"**
   - One row per drug per state (plus a national row), per year.
   - Download **5 years** (for example 2019 to 2023) so we can see trends.
   - Columns to expect (check the data dictionary on the CMS page, since names can change between years): geography level and state, brand name, generic name, total prescribers, total claims, total 30-day fills, total drug cost, total beneficiaries, plus 65+ breakdowns and an opioid flag.
2. **Optional later: "Medicare Part D Spending by Drug"**
   - Drug-level spending, average spend per dosage unit, and year-over-year change. Useful for checking my price results against CMS's own numbers.

Raw CSVs go in `data/raw/` and are **never committed to GitHub** (they're large). The README should explain how to download them.

## Tech stack

- **Python** (pandas, psycopg2 or SQLAlchemy, python-dotenv)
- **PostgreSQL** running in **Docker**
- **DBeaver** for exploring and querying the database
- **Git and GitHub**
- Later phases: matplotlib or Plotly for charts, statsmodels for forecasting
- LLM phases: an LLM API with tool calling (Claude API or OpenAI), or a local model through **Ollama** to keep it free; pgvector (a Postgres extension) for the document search part; Streamlit for a simple chat UI

## Project structure

```
pbm-project/
  data/
    raw/              # downloaded CSVs (gitignored)
  sql/
    schema.sql        # table definitions
    analysis/         # one .sql file per analysis question
  src/
    extract.py        # read raw CSVs
    transform.py      # clean and standardize
    load.py           # write to Postgres
    run_pipeline.py   # runs extract -> transform -> load in order
    ai_analyst/       # Phases 7 to 9: LLM tools, prompts, RAG, chat app
  evals/              # eval questions, known answers, scoring script
  notebooks/          # exploration and charts
  tests/              # data checks
  .env                # DB password (gitignored)
  .gitignore
  docker-compose.yml  # added in Phase 2
  README.md
```

## Phases

### Phase 0: Setup
- Docker Desktop running, Postgres container up, DBeaver connected
- Project folder, git repo, `.gitignore` (data/raw, .env), Python virtual environment
- Download one year of the primary dataset

**Done when:** I can connect to Postgres in DBeaver and the CSV is in `data/raw/`.

### Phase 1: Ingest one year
- `extract.py`: read the CSV and print the row count and column names
- `transform.py`: rename columns to snake_case, fix data types (costs and counts become numbers), handle missing values, add a `year` column
- `load.py`: write the cleaned data into a staging table in Postgres
- `run_pipeline.py`: runs all three, printing the row count at each step

**Done when:** the row count matches across extract, transform and load, and I can query the table in DBeaver.

### Phase 2: Multi-year, safe reruns, validation
- Load all 5 years
- **Idempotency:** running the pipeline twice must not create duplicate rows. Decide between replacing the table, deleting that year before loading it, or upserting, and explain the tradeoff.
- Validation checks: row counts per year, no duplicate (drug, state, year) rows, no negative costs, and national totals that roughly match the sum of the states
- Add `docker-compose.yml` so Postgres starts with one command

**Done when:** I can rerun the full pipeline and get identical results, and the checks pass.

### Phase 3: Data model (star schema)
- `dim_drug` (brand name, generic name, opioid flag, brand vs generic)
- `dim_geography` (state code, state name, region)
- `dim_year`
- `fact_drug_spend` (keys plus total claims, total 30-day fills, total cost, total beneficiaries, total prescribers)
- Draw the ERD

**Done when:** every fact row joins to its dimensions, and I can explain why a star schema is used for analytics.

### Phase 4: SQL analysis (this is also my SQL practice)
Each question gets its own `.sql` file and teaches one SQL concept:
1. Top 20 drugs by total spend in the latest year (**GROUP BY, ORDER BY, LIMIT**)
2. Spend per beneficiary by state (**JOIN** to dimensions, division)
3. Brand vs generic share of claims and spend (**CASE WHEN**)
4. Year-over-year spend growth by drug (**CTE plus LAG window function**)
5. Rank drugs by growth within each state (**RANK or ROW_NUMBER with PARTITION BY**)
6. Drugs that make up 50% of total spend (**running total window function**)

**Done when:** all 6 queries run and I can explain each one out loud.

### Phase 5: Utilization vs price breakdown (the main insight)
For each drug, break the change in spend from one year to the next into parts.

Example with real numbers:
- Year 1: 1,000 claims at $50 per claim = $50,000
- Year 2: 1,200 claims at $55 per claim = $66,000
- Total change = $16,000
  - **Utilization effect** = (1,200 - 1,000) x $50 = **$10,000** (more prescriptions)
  - **Price effect** = ($55 - $50) x 1,000 = **$5,000** (higher cost per claim)
  - **Interaction** = 200 x $5 = **$1,000** (both changing at once)
  - Check: $10,000 + $5,000 + $1,000 = $16,000

Build this in SQL or pandas for every drug and state, then answer:
- Which drugs' growth is mostly price-driven vs utilization-driven?
- Which therapeutic areas or drugs should a PBM focus on, and with which lever?

**Done when:** I have a table and chart of the biggest spend drivers and a short written takeaway.

### Phase 6: Simple forecast
- Forecast next year's spend for the top drugs using what I already know (Random Walk with Drift, linear trend, or Holt's method)
- Compare forecasts with a holdout year and report MAE

**Done when:** I can say how accurate the forecast was and why I picked that method.

### Phase 7: AI analyst, part 1 (text-to-SQL with tool calling)
The LLM never makes up numbers. It decides **what to query**, my code runs the query, and the LLM explains the **real results**.
- Create a **read-only Postgres user** that can only run SELECT on the star schema tables. This is the main safety guardrail.
- Write a `run_sql` tool: it takes a SQL string, checks that it's a single SELECT (reject INSERT, UPDATE, DELETE, DROP), adds a row LIMIT, runs it with a timeout, and returns the rows.
- Give the LLM a short description of the schema (table names, columns, what each means, like "total_drug_cost is in USD for the whole year").
- Flow: user question, then the LLM calls `run_sql`, then my code runs it, then the LLM writes a plain-English answer that cites the numbers it got back.
- Also give the LLM a tool for my Phase 5 breakdown, so "is it price or volume?" uses my tested logic instead of SQL the model writes on the fly.
- Log every question, generated SQL, result row count and answer to a table (observability).

**Done when:** I can ask 5 different business questions and get correct, grounded answers, and a "DROP TABLE" attempt gets blocked.

### Phase 8: AI analyst, part 2 (document search, RAG)
Some questions aren't in the numbers, like "What does Part D's coverage gap mean?" or "What is a formulary tier?"
- Collect a small set of public documents: CMS Part D data methodology notes and a few Medicare Part D explainers.
- Split them into chunks, create embeddings, and store them in Postgres with **pgvector**.
- Add a `search_docs` tool that finds the most relevant chunks for a question.
- The LLM decides whether a question needs data (`run_sql`), documents (`search_docs`), or both, and **cites which document** each fact came from.

**Done when:** a mixed question like "Which drugs are driving spend, and how does the coverage gap affect patients on them?" uses both tools and cites sources.

### Phase 9: Evaluation (this is what makes it real)
- Build an **eval set of 20 to 30 questions** with known correct answers I calculate myself in SQL.
- Write a script that runs every question through the AI analyst and scores:
  - **Correctness:** did the number in the answer match my known answer?
  - **SQL validity:** did the generated query run without errors?
  - **Grounding:** does every number in the answer come from the query results?
  - **Refusals:** does it say "I don't know" for questions the data can't answer, instead of guessing?
- Report an accuracy score, then improve it (better schema descriptions, example queries in the prompt) and show the before and after numbers.

**Done when:** I have an eval score I can put on my resume, like "answered 26 of 30 test questions correctly, up from 18 after prompt and schema improvements."

### Phase 10: Polish for GitHub and interviews
- A simple **Streamlit chat app** so anyone can try the AI analyst
- README: business question, data source, architecture diagram (pipeline, star schema, LLM tools), how to run it, key findings with 1 or 2 charts, and the eval results
- Clean commit history and no secrets or API keys in the repo
- Write 2 or 3 resume bullets with real numbers from my results (pipeline scale, key spend finding, eval accuracy)

## Rules for the whole project

- Never commit the `.env` file or raw data
- Every pipeline step prints row counts (reconciliation)
- Reruns must be safe (no duplicates)
- Keep SQL in `.sql` files, not buried in Python strings, when possible
- API keys live in `.env` only, never in code
- The LLM only gets read-only database access, and every number it states must come from a query result
- Write a short note in the README after each phase about what I learned or what broke

## First task

Start me on **Phase 0**. Check that Docker and Postgres are running and DBeaver is connected, then give me my first coding task: `extract.py`.
