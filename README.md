# Data Agent

A multi-agent system built with LangGraph that takes a plain-English request and handles it as either a SQL analysis task or an ETL task. A router agent classifies the request and passes it to a SQL Analyst agent or an ETL Analyst agent.

Current version: 0.1.0. The router, SQL agent and ETL agent all work end to end. The Trust Layer described under [Roadmap](#roadmap-trust-layer) is planned and not implemented yet.

## Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Quick start](#quick-start)
- [Project structure](#project-structure)
- [Usage](#usage)
- [How the agents work](#how-the-agents-work)
- [State schemas](#state-schemas)
- [Roadmap: Trust Layer](#roadmap-trust-layer)
- [Troubleshooting](#troubleshooting)
- [Security notes](#security-notes)

## Overview

| Request | Routed to | What happens |
|---|---|---|
| "Show me the top 5 users by rating" | SQL Analyst | Schema lookup, SQL generation, safety check, execution, plain-language answer |
| "Extract data from this API and save it as CSV" | ETL Analyst | Fetch, normalize, save |
| "Filter rides.csv to rating > 4.5 and save as JSON" | ETL Analyst | Generate Pandas code, run it, save the result |

## Architecture

```
                 +--------------------------+
  user query --> |   Data Agent (router)    |
                 +------------+-------------+
                     +--------+--------+
                     v                 v
              +-------------+   +-------------+
              | SQL Analyst |   | ETL Analyst |
              +-------------+   +-------------+
               curate question    extract_load
               schema context     transform_load
               SQL generation     code execution
               safety check
               execution
               answer
```

Flow: user input -> router node -> conditional edge -> specialist agent -> structured result.

## Features

- **Routing:** each request is classified as `sql` or `etl`, with a short reason.
- **SQL agent:** natural language to SQL, schema context pulled from the database, safety validation, PostgreSQL execution.
- **ETL agent:** API extraction and Pandas transformations, with CSV, JSON or Parquet output.
- **Model selection by complexity:** a fast model for simple tasks, a mid-tier model for medium tasks, Claude for hard tasks. Configurable through `.env`.
- **Safety checks:** `INSERT`, `UPDATE`, `DELETE`, `DROP` and `ALTER` are blocked before execution. Structured outputs are validated with Pydantic. Credentials stay in `.env`.

## Quick start

Requires Python 3.12+, a PostgreSQL database, and an Anthropic and/or OpenAI API key.

```bash
git clone <your-repo-url>
cd Data_Agent
python -m venv .venv
source .venv/bin/activate        # Windows: .\.venv\Scripts\Activate.ps1
pip install -e .                 # or: uv pip install -r requirements.txt
```

Create a `.env` file:

```env
ANTHROPIC_API_KEY=your_claude_api_key
OPENAI_API_KEY=your_openai_api_key

host=localhost
port=5432
user=postgres
password=your_password
database=data_agent_db

# optional model overrides
LLM_MODEL_LOW=gpt-3.5-turbo
LLM_MODEL_MEDIUM=gpt-4-turbo
LLM_MODEL_HIGH=claude-3-opus
```

Load the sample data, then run the app:

```bash
python feed_db.py    # loads the CSVs in data/ into PostgreSQL
python main.py
```

## Project structure

```
Data_Agent/
├── agents/
│   ├── data_agent.py      # router agent
│   ├── sql_analyst.py     # SQL agent
│   └── etl_analyst.py     # ETL agent
├── Models/
│   └── schema.py          # Pydantic state schemas
├── utils/
│   ├── database.py        # PostgreSQL helpers
│   ├── etl_tools.py       # ETL tools
│   └── llm_pick.py        # LLM selection by complexity
├── data/                  # sample CSVs (rides, users, payments, ratings, vehicles)
│   ├── extract/
│   └── transform/
├── main.py
├── feed_db.py
└── pyproject.toml
```

## Usage

```python
from agents.data_agent import data_agent
from langchain_core.messages import HumanMessage

response = data_agent.invoke({
    "messages": [HumanMessage(content="Show me the top 5 users with the highest ratings")],
    "route_response": ""
})
print(response)
```

**ETL extraction**

> "Extract the data from `https://pokeapi.co/api/v2/pokemon` and save it to data/extract as CSV."

The router picks ETL, the agent calls `extract_load_tool`, normalizes the JSON and saves `data/extract/extracted_data.csv`.

**ETL transformation**

> "Transform rides.csv to keep rides with rating > 4.0 and save as JSON."

The router picks ETL, the agent generates Pandas code, runs it, and writes the result to `data/transform/`.

## How the agents work

### Data Agent (router): `agents/data_agent.py`

Uses structured output (`RouterSchema`) to classify the request. A conditional edge then sends the state to the SQL or ETL agent.

### SQL Analyst: `agents/sql_analyst.py`

1. Curate the question for clarity
2. Fetch schema details from PostgreSQL
3. Build the prompt context
4. Generate the SQL
5. Check safety (`is_safe`: Yes / No, with comments)
6. Execute the validated query (limited to 10 rows unless asked otherwise)
7. Write the answer in plain language

### ETL Analyst: `agents/etl_analyst.py`

Two tools are bound to the LLM:

- `extract_load_tool`: API -> structured data -> storage
- `transform_load_tool`: Pandas transformation -> saved result

Supported formats: CSV (default), JSON, Parquet.

## State schemas

```python
class RouterSchema(BaseModel):
    answer: Literal["sql", "etl"]
    comments: str

class DataAgentSchema(BaseModel):
    messages: List
    route_response: str

class AgentSchema(BaseModel):          # SQL agent state
    messages: List
    user_question: str
    curated_ques: str
    prompt_query_context: str
    generated_sql_query: str
    is_safe: Literal["Yes", "No"]
    comments: str
    sql_query_execution_result: str
    final_answer: str

class ETLAgentSchema(BaseModel):
    messages: List
```

## Roadmap: Trust Layer

Status: planned, not implemented yet.

The agent currently returns an answer and nothing else. The goal of this extension is for every answer to come with evidence, so wrong answers are easy to spot instead of being delivered with confidence.

1. **Verifier node.** A new step after SQL execution that checks the result against the original question. It asks two things: does the generated query answer what was asked, and do the returned rows support the stated conclusion? It returns a structured verdict (`verdict`, `confidence`, `issues`).
2. **Evidence record.** Each response includes the executed SQL, the rows it returned, and a short note on why the answer holds, so a user can audit it.
3. **Confidence-based retry.** Answers below a confidence threshold are retried once with a stronger model. If they are still low, they are returned with a clear "low confidence" flag instead of being presented as certain.
4. **Eval harness.** A small set of question and expected-answer pairs on the sample data, run with a single command. It measures routing accuracy and SQL correctness so changes can be compared against a baseline.
5. **Run log.** Each request is appended to a JSONL file (question, route, SQL, verdict, confidence, model used) to make failures easier to debug.

## Troubleshooting

| Problem | Fix |
|---|---|
| Database connection failed | Check that PostgreSQL is running and the `.env` credentials are correct |
| API key not found | Set `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` in `.env` |
| "SQL query unsafe" | The query tried a write or schema change. Ask it as a read-only question |
| Module not found | Activate the virtual environment and reinstall dependencies |

## Security notes

- SQL is validated before execution and write operations are blocked.
- Credentials live in `.env`, never in code.
- The ETL agent runs LLM-generated Pandas code. Review generated code before pointing it at important data.
