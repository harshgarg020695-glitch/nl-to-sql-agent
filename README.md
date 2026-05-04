# NL-to-SQL Agent (Local Ollama)

## What it does

Business analysts in data-sensitive organisations — finance, legal, healthcare — need to query internal databases using plain English, but can't route those queries through cloud APIs where table schemas and row values would leave the building. This project solves that with a ReAct-style SQL agent that runs entirely on local hardware: no data ever leaves the machine, there are no per-query API charges regardless of query volume, and the same agent works against SQLite for prototyping and MySQL for production.

## Architecture

| Component | Choice | Reason |
|---|---|---|
| LLM inference | Ollama (`llama3.1`, local) | Zero per-query cost; all data stays on-premise; no rate limits |
| Agent framework | LangChain `create_sql_agent` + `SQLDatabaseToolkit` | Built-in ReAct loop: generates SQL → executes → self-corrects on error |
| Database (demo) | SQLite (`company.db`) | No server required; ships with Python |
| Database (production) | MySQL (optional Part 3) | Drop-in swap via SQLAlchemy connection string; no agent code change |

**Why local Ollama and not Groq/OpenAI?**
The earlier cells in the notebook used Groq to validate the agent logic. The final architecture intentionally switches to Ollama for three reasons: (1) zero per-query cost at any scale, (2) on-premise data privacy — SQL queries containing sensitive business data never leave the host, and (3) no rate-limit interruptions during long multi-step agent runs.

## How to run

**Prerequisites:** [Ollama](https://ollama.com) installed and running, Python 3.10+

```bash
# 1. Pull the model (one-time, ~4.7 GB)
ollama pull llama3.1

# 2. Clone and enter repo
git clone https://github.com/harshgarg020695-glitch/nl-to-sql-agent
cd nl-to-sql-agent

# 3. Create virtual environment
python -m venv venv && source venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Launch notebook
jupyter notebook assignment.ipynb
```

Run all cells in order. The agent connects to the bundled `company.db` by default. For MySQL integration, update the connection string in the MySQL section as shown in the notebook comments.

**No .env or cloud API key required** for the main Ollama-based cells.

## Live demo

Local deployment only — see Architecture for reasoning.

This project is intentionally not deployed to any cloud service. Deploying it would defeat its primary design constraint: on-premise data privacy. The agent is designed to run on the analyst's own machine alongside their database.

> GitHub: https://github.com/harshgarg020695-glitch/nl-to-sql-agent
