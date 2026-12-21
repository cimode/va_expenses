# VA Expenses

A console-based personal finance assistant built with LangGraph and Claude: you describe expenses in plain language, and an agent records them in SQLite, summarizes spending, analyzes monthly trends and suggests a budget. It is a learning project for multi-step agent graphs with tool calling.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-0.3+-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Anthropic Claude](https://img.shields.io/badge/Claude-3.5_Haiku-D97757?style=flat-square&logo=anthropic&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

## Highlights

- **Explicit agent graph.** `main_graph.py` defines a `StateGraph` with four nodes: `intent_analyzer` → `data_retriever` → `assistant` ⇄ `tools`. Intent and retrieved data are injected as system messages, so the tool-calling assistant starts each turn with context.
- **Intent classification step.** `agents/analyzer.py` prompts Claude (temperature 0) to return JSON with one of six intents (`ADD_EXPENSE`, `ADD_INCOME`, `GET_SUMMARY`, `CREATE_BUDGET`, `ANALYZE_TREND`, `GENERAL_ADVICE`), a confidence score and extracted fields (amount, category, date). It strips Markdown code fences before parsing and falls back to an `ERROR` intent instead of raising.
- **Typed tools over a real database.** `tools/utils.py` exposes four LangChain `@tool` functions (`add_expense`, `get_expense_summary`, `suggest_budget`, `analyze_spending_trend`) backed by parameterized SQLite queries in `tools/db.py`. Records are dataclasses (`tools/schemas.py`); the schema is created on import.
- **Per-session memory.** The graph is compiled with a `MemorySaver` checkpointer and each console session gets its own `thread_id`, so follow-up questions keep the conversation context.
- **Configuration from the environment.** Model and database path come from `.env` (`config.py`), defaulting to `claude-3-5-haiku-latest` and `data/expenses.db`.

## Architecture

```mermaid
flowchart LR
  START --> A[intent_analyzer]
  A --> R[data_retriever]
  R --> S[assistant]
  S -->|tool call| T[tools]
  T --> S
  S -->|final answer| END
  T -.-> DB[(SQLite)]
  R -.-> DB
```

## Tech stack

Python, LangGraph, LangChain (`langchain-anthropic`, `langchain-core`), Claude 3.5 Haiku, SQLite, python-dotenv.

## Getting started

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "ANTHROPIC_API_KEY=your_key" > .env
python console.py
```

Optional variables: `LLM_MODEL`, `DB_PATH`.

In the console, try `I spent $45 on groceries yesterday`, `What did I spend on food this month?` or `Create a budget for me`. Type `help`, `clear` or `exit`.

## Project structure

```
console.py         console UI and chat loop (entry point)
main_graph.py      LangGraph definition
agents/            intent analyzer, data retriever, financial advisor
tools/             LangChain tools, SQLite access, dataclasses
state/             graph state (extends MessagesState)
config.py          environment configuration
```

## Status and next steps

This is a work in progress. A FastAPI + WebSocket API is being built on the `dev` branch.

- The `assistant` conditional edge maps `"action"` to the tools node, while current LangGraph `tools_condition` returns `"tools"`. That mapping has to be updated before tool calls can run through the graph.
- `main.py` is an earlier single-node version and is not the entry point; `langgraph.json` still points to it. Both should be updated or removed.
- `agents/advisor.py` (`FinancialAdvisor`) is written but not yet wired into the graph.
- Add tests for the SQLite layer and the tools, and use structured output (tool-based JSON) in the analyzer instead of parsing free text.

---

Built by [Cristian Moreno](https://cimodev.vercel.app) · [LinkedIn](https://www.linkedin.com/in/cristianfmorenoc)
