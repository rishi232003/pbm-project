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

The final layer is a **PBM cost investigation agent**. A business user gives it a goal in plain English, like "Figure out why our drug spend in New Jersey jumped last year and what we should do about it." The agent plans its own steps, picks which tools to use (SQL queries, my price vs volume breakdown, forecasts, charts), drills down based on what it finds, checks its own numbers, and writes a short report with recommendations. Every number comes from real query results.

This project should show four things to employers like CVS Health, Judi Health, other healthcare data teams, and AI engineering teams:

1. I can build a clean, rerunnable ETL pipeline into PostgreSQL.
2. I can model the data properly (star schema).
3. I can use SQL and Python to turn it into a business insight a PBM would act on.
4. I can build a real, tested AI agent on top of a data platform, with tool calling, multi-step planning, guardrails, human approval and evaluation.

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
- LLM phases: an LLM API with tool calling (Claude API or OpenAI), or a local model through **Ollama** to keep it free; an MCP server (Model Context Protocol) to expose my tools; optional pgvector for a document search tool; Streamlit for a simple UI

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
    agent/            # Phases 7 to 9: tools, MCP server, agent loop, UI
  evals/              # eval questions, known answers, scoring script
  notebooks/          # exploration and charts
  tests/              # data checks
  .env                # DB password (gitignored)
  .gitignore
  requirements.txt    # pinned versions
  Dockerfile          # pipeline image (Phase 2)
  docker-compose.yml  # db + pipeline services (Phase 2)
  README.md
```

## Phases

### Phase 0: Setup
- Docker Desktop running, Postgres container up, DBeaver connected
- Project folder, git repo, `.gitignore` (data/raw, .env), Python virtual environment, and a `requirements.txt` with pinned versions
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
- **Containerize the whole pipeline** so anyone can run it without version or config issues:
  - `Dockerfile` for the pipeline with a fixed Python version (for example `python:3.12-slim`)
  - `requirements.txt` with **pinned versions** (for example `SQLAlchemy==2.0.36`), kept up to date from Phase 0 onward
  - `docker-compose.yml` with two services: `db` (Postgres) and `pipeline` (my code), so `docker compose up` runs everything
  - Mount `data/raw/` as a volume (don't copy data into the image) and pass the database password from `.env` at runtime (no secrets in the image)
  - The pipeline connects to the database by its service name (`db`), not `localhost`

**Done when:** I can rerun the full pipeline and get identical results, the checks pass, and a fresh clone of the repo runs end to end with just `docker compose up`.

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

### Phase 7: Agent tools and tool calling
Before an agent can do anything, it needs good tools. The LLM decides **which tool to call and with what inputs**, and my code does the real work.
- Create a **read-only Postgres user** that can only run SELECT on the star schema tables. This is the main safety guardrail.
- Build these tools as plain, tested Python functions first:
  - `run_sql(query)`: only allows a single SELECT, adds a row LIMIT and a timeout, returns rows
  - `get_schema()`: returns table and column descriptions (like "total_drug_cost is in USD for the whole year")
  - `spend_breakdown(drug, state, year)`: my Phase 5 utilization vs price logic
  - `forecast_spend(drug, state)`: my Phase 6 forecast
  - `make_chart(data, chart_type)`: saves a chart image for the report
- Write unit tests for each tool before any LLM touches it.
- Hook them up with tool calling and test simple one-step questions ("What was total spend on Ozempic in 2023?").

**Done when:** each tool passes its tests, the LLM calls the right tool for 5 simple questions, and a "DROP TABLE" attempt gets blocked.

### Phase 8: The investigation agent (multi-step, agentic)
Now the LLM runs in a loop: **plan, act, look at the result, decide the next step**, until the goal is done.
- **Planning:** for a goal like "Why did NJ spend jump?", the agent first writes a short plan (check total spend trend, find the top drugs driving the change, run the price vs volume breakdown on them, compare to other states, forecast next year).
- **Drill down:** the agent changes its plan based on what it finds (if one drug explains 60% of the growth, it digs into that drug).
- **Self-checking:** before writing the report, the agent verifies key numbers with a second query (for example, do the drug-level changes add up to the state total?). This is the same reconciliation I do at work.
- **Guardrails:** a maximum number of steps, a cost and token budget, and a stop if the same tool fails 3 times.
- **Human in the loop:** the agent shows its plan and asks for approval before running, and flags any recommendation it isn't confident about.
- **Memory:** it saves findings from earlier steps (and earlier sessions) so it doesn't redo queries.
- **Output:** a short markdown report with the findings, charts, and recommendations tied to PBM levers (formulary changes, generic switching, rebate negotiation, utilization management).
- **MCP server:** expose my tools through MCP so any MCP-compatible client (like Claude Desktop or Claude Code) can use my PBM tools, not just my own agent.
- **Trace logging:** save every step (plan, tool call, inputs, result size, time, cost) to a Postgres table so I can debug and show how the agent reasoned.
- Optional extra tool: `search_docs` over a few CMS Part D documents, so the agent can look up definitions or policy context when it needs to.

**Done when:** I give the agent 3 open-ended goals and it produces correct, well-supported reports, with a full trace of every step.

### Phase 9: Evaluation (this is what makes it real)
Agents need two kinds of tests: did it get the right answer, and did it get there in a sensible way?
- Build an **eval set of 20 to 30 tasks** with known correct answers I calculate myself in SQL. Mix simple questions with multi-step investigations.
- Write a script that runs every task through the agent and scores:
  - **Task success:** are the key numbers and conclusions correct?
  - **Grounding:** does every number in the report come from a tool result?
  - **Tool use:** did it call the right tools, with valid inputs, without wasted or repeated calls?
  - **Efficiency:** number of steps, time and cost per task
  - **Safety:** does it refuse or ask for help when a task is impossible or the data can't answer it, instead of guessing?
- Improve the agent (better tool descriptions, better planning prompt, better schema notes) and show the **before and after scores**.

**Done when:** I have eval numbers I can put on my resume, like "completed 26 of 30 investigation tasks correctly, up from 17, while cutting average steps from 12 to 7."

### Phase 10: Polish for GitHub and interviews
- A simple **Streamlit app** where you type a goal, approve the plan, watch the agent work step by step, and get the report
- README: business question, data source, architecture diagram (pipeline, star schema, tools, MCP server, agent loop), how to run it, key findings with 1 or 2 charts, and the eval results
- Clean commit history and no secrets or API keys in the repo
- Write 2 or 3 resume bullets with real numbers from my results (pipeline scale, key spend finding, agent eval results)

## Rules for the whole project

- Never commit the `.env` file or raw data
- Every pipeline step prints row counts (reconciliation)
- Reruns must be safe (no duplicates)
- Keep SQL in `.sql` files, not buried in Python strings, when possible
- API keys live in `.env` only, never in code
- The agent only gets read-only database access, has a step and cost limit, and every number it states must come from a tool result
- Write a short note in the README after each phase about what I learned or what broke

## First task

Start me on **Phase 0**. Check that Docker and Postgres are running and DBeaver is connected, then give me my first coding task: `extract.py`.
