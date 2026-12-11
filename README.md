# Analytics Agent

An AI assistant for asking questions about sample e-commerce data. It uses an LLM to plan analysis, query PostgreSQL with read-only SQL, and check its answer against the query results.

## Current project status

This is a local prototype with a Streamlit chat interface and a FastAPI backend. The API creates sessions, answers questions, and retrieves conversation history from PostgreSQL.

## Interface preview

The Streamlit chat shows questions in French and English about sample e-commerce data. Expand a response’s SQL section to inspect the generated query and its result.

<details>
<summary>View the full interface screenshot</summary>

![Analytics Agent chat with French and English questions, sales analysis, and expanded SQL results](docs/images/analytics-agent-streamlit.png)

</details>

## Highlights

- **Agent workflow:** LangGraph, LangChain tools, and a reflection step
- **Local model:** Ollama, configurable with `MODEL_NAME`
- **Database:** PostgreSQL with SQL checks, a 3-second query timeout, and a 500-row result limit
- **API:** FastAPI endpoints for health checks, session creation, questions, and conversation history
- **Sample data:** deterministic e-commerce data for exploring business questions
- **RAG groundwork:** the agent receives database schema context to guide SQL generation, and the database defines a pgvector-ready `knowledge_chunks` table. Document ingestion, embedding generation, and vector retrieval are planned, but not implemented yet.

## Tech stack

Python · Streamlit · FastAPI · LangGraph · LangChain · Ollama · PostgreSQL · Docker Compose

## Run locally

### Requirements

- Python 3.11 or newer
- Docker with the Compose plugin
- [Ollama](https://ollama.com/)

Run the commands below from the project root.

### 1. Configure the environment and install dependencies

```bash
test -f .env || cp .env.example .env
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

For a new `.env`, choose a local database password and set `POSTGRES_PASSWORD`. Replace the `POSTGRES_PASSWORD` placeholder in `DB_URL` with the same password. Keep `MODEL_NAME=qwen2.5:7b-instruct` to use the model in the next step.

### 2. Start Ollama and download the model

If `ollama list` cannot reach the server, run `ollama serve` in a separate terminal and leave it running. Download the model configured in `.env` if it is missing from the list.

```bash
ollama pull qwen2.5:7b-instruct
```

### 3. Start PostgreSQL and load the sample data

```bash
docker compose up -d postgres
docker compose exec postgres pg_isready -h 127.0.0.1 -U analytics -d analytics_db
```

Once PostgreSQL reports `accepting connections`, run the seed script for a fresh database. Rerunning the script clears and recreates the sample business data.

```bash
python scripts/seed_business_data.py
```

### 4. Start the FastAPI server

```bash
python -m uvicorn src.api.app:app --reload
```

Leave the server running. Its interactive documentation is at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

### 5. Start the Streamlit interface

Open another terminal in the project root and activate the same virtual environment.

```bash
source .venv/bin/activate
python -m streamlit run streamlit_app.py
```

Open the chat at [http://localhost:8501](http://localhost:8501) and try asking “Which product category generated the most revenue in September 2026?”

The interface connects to `http://127.0.0.1:8000` by default. If you run the API at a different address, set `API_URL` when starting Streamlit.

```bash
API_URL=http://127.0.0.1:8001 python -m streamlit run streamlit_app.py
```

The API stores messages in PostgreSQL. The sidebar lists conversations created during the current browser session.

## API endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Check that the API is running |
| `POST` | `/api/sessions` | Create a conversation and receive its UUID |
| `POST` | `/api/sessions/{session_id}/messages` | Ask a question in that conversation |
| `GET` | `/api/sessions/{session_id}/messages` | Retrieve saved conversation messages |

Send a JSON body with a `message` field when posting a question to a session.

```json
{"message": "Which product category had the highest sales in 2026?"}
```

## Project structure

```text
src/
  agent/        LangGraph workflow, model setup, prompts, and nodes
  api/          FastAPI application, routes, and request/response schemas
  database/     PostgreSQL connection, SQL guardrails, and query executor
  persistence/  Session and message repositories
  services/     Agent orchestration and conversation handling
  tools/        SQL execution and database schema context (RAG groundwork)
database/       PostgreSQL schema
docs/images/    Interface screenshots
scripts/        Sample business data generator
compose.yaml    Local PostgreSQL service
streamlit_app.py  Streamlit chat interface
```
