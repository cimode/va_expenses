<h1 align="center">VA Expenses</h1>
<p align="center"><b>A console finance assistant: describe expenses in plain language and a LangGraph agent records and analyzes them.</b><br><sub>Personal learning project for multi-step agent graphs with tool calling (work in progress)</sub></p>
<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-0.3+-1C3C3C?style=flat-square&logo=langchain&logoColor=white">
  <img alt="Claude" src="https://img.shields.io/badge/Claude-3.5_Haiku-D97757?style=flat-square&logo=anthropic&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white">
</p>

<table>
<tr><td width="25%"><b>What</b></td><td>Chat in the terminal to record expenses, get summaries, monthly trends and a suggested budget, stored in SQLite.</td></tr>
<tr><td><b>Why it's interesting</b></td><td>An explicit LangGraph state graph: intent classification, data retrieval, then a tool-calling assistant with per-session memory.</td></tr>
<tr><td><b>Stack</b></td><td>Python, LangGraph, LangChain (langchain-anthropic, langchain-core), Claude 3.5 Haiku, SQLite, python-dotenv</td></tr>
</table>

## Highlights

- **Explicit agent graph** — `StateGraph` with `intent_analyzer` → `data_retriever` → `assistant` ⇄ `tools`; intent and data are injected as system messages (`main_graph.py`).
- **Intent classification** — Claude at temperature 0 returns JSON with one of six intents, a confidence score and extracted fields; falls back to an `ERROR` intent instead of raising (`agents/analyzer.py`).
- **Typed tools over a real database** — four LangChain `@tool` functions backed by parameterized SQLite queries and dataclass records (`tools/utils.py`, `tools/db.py`, `tools/schemas.py`).
- **Per-session memory** — compiled with a `MemorySaver` checkpointer and one `thread_id` per console session (`console.py`).

## Getting started

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "ANTHROPIC_API_KEY=your_key" > .env
python console.py
```

Try `I spent $45 on groceries yesterday`, `What did I spend on food this month?` or `Create a budget for me`. Commands: `help`, `clear`, `exit`.

<details><summary><b>Configuration</b></summary>

Model and database path come from `.env` (`config.py`). Optional variables: `LLM_MODEL` (default `claude-3-5-haiku-latest`) and `DB_PATH` (default `data/expenses.db`). The SQLite schema is created on import.

The six intents are `ADD_EXPENSE`, `ADD_INCOME`, `GET_SUMMARY`, `CREATE_BUDGET`, `ANALYZE_TREND` and `GENERAL_ADVICE`. The analyzer strips Markdown code fences before parsing. The tools are `add_expense`, `get_expense_summary`, `suggest_budget` and `analyze_spending_trend`.

</details>

<details><summary><b>Architecture</b></summary>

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

</details>

<details><summary><b>Project structure</b></summary>

```
console.py         console UI and chat loop (entry point)
main_graph.py      LangGraph definition
agents/            intent analyzer, data retriever, financial advisor
tools/             LangChain tools, SQLite access, dataclasses
state/             graph state (extends MessagesState)
config.py          environment configuration
```

</details>

<details><summary><b>Trade-offs and next steps</b></summary>

This is a work in progress. A FastAPI + WebSocket API is being built on the `dev` branch.

- Known bug: the `assistant` conditional edge maps `"action"` to the tools node, while current LangGraph `tools_condition` returns `"tools"`. That mapping has to be updated before tool calls can run through the graph.
- `main.py` is an earlier single-node version and is not the entry point; `langgraph.json` still points to it. Both should be updated or removed.
- `agents/advisor.py` (`FinancialAdvisor`) is written but not yet wired into the graph.
- Add tests for the SQLite layer and the tools, and use structured output (tool-based JSON) in the analyzer instead of parsing free text.

</details>

---
<sub>Built by <a href="https://cimodev.vercel.app">Cristian Moreno</a> · <a href="https://www.linkedin.com/in/cristianfmorenoc">LinkedIn</a> · <a href="https://github.com/cimode">More repos</a></sub>
