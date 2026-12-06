# Team process (for contributors)

How we split and run the work. Sections are numbered because `CLAUDE.md` refers to them.

## 1. Read this first: what our data actually contains

See [The data](../README.md#the-data) in the README; the full profile is in [`data/README.md`](../data/README.md).

## 2. Architecture and the five interfaces

The diagram is in [Architecture](../README.md#architecture) in the README.

**Each member exposes exactly one interface.** Everything else a member builds is internal to their
part, and nobody imports anybody else's internals:

| Member | The ONE interface they expose | Consumed by | Status today |
|---|---|---|---|
| **Wade Chen** | `retrieval.search.search_products(RagSearchInput) -> RagSearchOutput` | Zihao Huang (inside `rag.search`), Yanxi Lu (retrieval eval) | **real** (hybrid search, filters, optional reranker) |
| **Zihao Huang** | The MCP server at `MCP_URL` with tools **`rag.search`** and **`web.search`** (discovery + JSON schemas) | Leo Liu (over the MCP protocol) | **real**: `rag.search` over the index, `web.search` via Serper (or the mock provider) |
| **Leo Liu** | `agent.runner.run_agent(text, session_id) -> AgentResult` | Tom Chen, Yanxi Lu | **real** (LangGraph agent with ProofAgent guards) |
| **Tom Chen** | `pipeline.run_voice_turn(audio, session_id) -> VoiceTurn` (+ the Streamlit app) | Yanxi Lu (voice eval), end users | **real** (ElevenLabs ASR and TTS, the real agent) |
| **Yanxi Lu** | `eval/results/summary.json` (`EvalSummary`) | Tom Chen's evaluation tab | **real**: `eval/results/summary.json` (the fixture `tests/fixtures/sample_eval_summary.json` is the fallback) |

All models live in [`src/voice_commerce/schemas.py`](../src/voice_commerce/schemas.py);
`tests/test_interfaces.py` pins all five signatures. **Nobody waits for anybody:** every consumer
codes against the stub today, and when the owner replaces the body nothing changes for the consumer.

## 3. Team and division of work

There are no intermediate checkpoints: every member builds their part to its final state.

| Member | Role | Owns (everything internal to their part) | Rubric points it drives |
|---|---|---|---|
| **Wade Chen** | Retrieval | Data cleaning, brand / materials / ingredients extraction, `price_per_oz` + `price_per_piece`, embeddings (API), Chroma + BM25 index, hybrid search + metadata filters, reranker (API), data preprocessing notebook, **index build scripts** (`make data`, `make index`), `docs/data_and_indexing.md` | Agentic RAG Quality (20) |
| **Zihao Huang** | MCP tool server | FastMCP server, both tools, LLM-facing tool descriptions, web-search API adapter (price / availability parsing), TTL cache, rate limit, request/response logging, domain restrictions, mock provider, **MCP build/run script** (`make mcp`), **MCP README** (`docs/mcp_server.md`) | MCP Server (15) |
| **Leo Liu** | Agent · integration lead | LangGraph graph + all nodes (router, planner, retriever with reconciler and needs judge, answer/critic), MCP client, **reconciliation**, **guardrails**, conversation memory, all prompts + **prompt disclosure**, `make agent`, `docs/architecture.md`, `docs/safety.md`; maintains the shared layer (`schemas.py`, `config.py`, `llm/`) | Functionality (25), Planning & Tool Use (10), Prompt Disclosure (5) |
| **Tom Chen** | Voice, UI, docs, demo | ASR + TTS (APIs), voice pipeline, Streamlit app (mic, transcript, step log, comparison table, citations, TTS playback, eval tab), **README + setup instructions**, **`.env.example`**, `Makefile` consistency, `make app`, slide deck, demo script, backup video | Functionality (25), UI/UX (8), Presentation (7) |
| **Yanxi Lu** | Evaluation | Retrieval golden set + ablation, ProofAgent config / traps / runs, scenario suite (incl. adversarial + fault injection), organizing the team's accent recordings, voice evaluation, scorecards v1 → v6 (ProofAgent v1 → v3), **failure analysis (≥ 2 cases)**, `make eval*`, `docs/evaluation.md` | ProofAgent Evaluation (10) |

Shared by everyone: 1–2 slides each (Tom Chen assembles), and recording voice clips for Yanxi Lu's eval set.

**Scope per member is the table above; the working rules are in `CLAUDE.md`.**

### 3.1 Why this split keeps people independent

- **One owner per piece of logic.** Reconciliation, guardrails, and all prompts live inside Leo Liu's agent,
  so no function crosses between Leo Liu and anyone else except `run_agent`. Zihao Huang's MCP server and Leo Liu's agent
  meet only at the MCP protocol (`tools/list` + `tools/call`): Leo Liu imports nothing of Zihao Huang's.
- **Stubs with final signatures** exist for all five interfaces, so a consumer never blocks on a producer.
- **The shared layer is already working:** `schemas.py`, `config.py`, `logging_utils.py`, `mocks.py`, and
  `llm/` (`get_chat_model()`, `get_embeddings()` over the hosted APIs). Wade Chen, Leo Liu, and Yanxi Lu can call the LLM or
  embedding APIs without waiting for anyone. Leo Liu maintains these files.
- **Settings:** each member edits only their own section of `config.py`, and adds the same variable to
  `.env.example` in the same PR (Tom Chen keeps that file tidy).
- **Build/run scripts:** each member writes their own `make` target; Tom Chen keeps the `Makefile` and README consistent.

## 4. Repository layout

```
.
├── INSTRUCTION.md              assignment (source of truth)
├── README.md                   project overview                                Tom Chen
├── CLAUDE.md                   rules Claude Code loads automatically in this repo
├── .env.example                every setting; copy to .env                     Tom Chen
├── pyproject.toml  Makefile    install / build / run entry points              Tom Chen (targets: each owner)
├── data/
│   ├── raw/                    the Kaggle CSV (committed)
│   ├── processed/              products.parquet (generated, gitignored)        Wade Chen
│   └── index/                  Chroma + BM25 (generated, gitignored)           Wade Chen
├── src/voice_commerce/
│   ├── schemas.py  config.py  logging_utils.py  mocks.py   shared layer (Leo Liu maintains)
│   ├── llm/                    get_chat_model / get_embeddings, prompt loader  shared (Leo Liu maintains)
│   ├── data/  retrieval/       cleaning, index, search_products()              Wade Chen
│   ├── mcp_server/             FastMCP server, web providers, cache, limiter   Zihao Huang
│   ├── agent/                  graph, nodes, runner, mcp_client, reconcile,    Leo Liu
│   │   └── guardrails/         input / tool / output guards, policies          Leo Liu
│   ├── voice/                  ASR + TTS adapters (hosted APIs)                Tom Chen
│   └── pipeline.py             run_voice_turn()                                Tom Chen
├── app/streamlit_app.py        UI                                              Tom Chen
├── prompts/                    every agent prompt + template + node mapping    Leo Liu
├── eval/
│   ├── proofagent/             agent.py entry, context/, traps/                Yanxi Lu
│   ├── scenarios/              stage-attributed scenario suite                 Yanxi Lu
│   ├── retrieval/              golden queries + ablation                       Yanxi Lu
│   ├── audio/                  team voice recordings + manifest                Yanxi Lu
│   └── results/                scorecards, tables, summary.json                Yanxi Lu
├── docs/                       architecture Leo Liu · safety Leo Liu · data Wade Chen · mcp_server Zihao Huang · voice_and_ui Tom Chen · evaluation Yanxi Lu
├── notebooks/                  01_data_ingestion.ipynb                         Wade Chen
└── tests/                      test_interfaces.py, test_contracts.py, fixtures/
```

## 5. Getting started

See [Quick start](../README.md#quick-start) in the README.

## 6. Final deliverables and owners

Every item in INSTRUCTION.md's "Expected Deliverables", "Documentation", "Final", and "Prompt
Disclosure" has exactly one owner:

| Deliverable (INSTRUCTION.md) | Owner | Where |
|---|---|---|
| Voice → ASR → agentic workflow → RAG/MCP → answer → TTS, end to end | Leo Liu (agent, integration), Tom Chen (voice ends) | `agent/`, `pipeline.py` |
| Private catalog retrieval, hybrid + metadata filters, unit normalization (price per oz) | Wade Chen | `retrieval/`, `products.parquet` |
| Two-tool MCP server, tool schemas, discovery, caching, rate limiting, logging | Zihao Huang | `mcp_server/`, `logs/mcp_tool_calls.jsonl` |
| ≥ 1 live MCP web comparison, reconciliation, conflict handling | Zihao Huang (live tool), Leo Liu (planning + reconciliation) | `web.search`, `agent/nodes/reconcile.py` |
| Citations (private doc IDs + live links) | Leo Liu (answer), Tom Chen (display) | `AgentResult.citations`, UI |
| Guardrails and safety checks | Leo Liu | `agent/guardrails/`, `docs/safety.md` |
| UI: mic, transcript, agent steps, comparison table, citations, TTS playback | Tom Chen | `app/` |
| ProofAgent: config, scenarios, adversarial cases, scorecard, ≥ 2 failure analyses, improvements | Yanxi Lu | `eval/`, `docs/evaluation.md` |
| Doc: data preprocessing and indexing (+ notebook) | Wade Chen | `docs/data_and_indexing.md`, `notebooks/` |
| Doc: LangGraph architecture | Leo Liu | `docs/architecture.md` |
| Doc: MCP server / tool schemas (MCP README) | Zihao Huang | `docs/mcp_server.md` |
| Doc: safety considerations | Leo Liu | `docs/safety.md` |
| Doc: evaluation methodology + results | Yanxi Lu | `docs/evaluation.md` |
| Setup instructions, README, `.env.example` | Tom Chen | `README.md`, `.env.example` |
| Index build scripts / MCP build scripts / other run scripts | Wade Chen / Zihao Huang / Leo Liu, Tom Chen, Yanxi Lu | `Makefile` targets |
| Prompt disclosure (all prompts, template, node mapping) | Leo Liu | `prompts/` |
| ≤ 7-min live demo + short presentation + backup video | Tom Chen (lead), all present | slides, demo script |
| Clean repository | everyone; Leo Liu reviews | |

**When the real implementations meet:** Wade Chen's real `search_products` → Zihao Huang's `rag.search` serves real
products → Leo Liu switches from `TOOLS_MOCK=1` to the running server → Tom Chen and Yanxi Lu switch from the
`run_agent` stub to the real agent → Yanxi Lu runs ProofAgent v1 → owners fix the analysed failures → Yanxi Lu runs v2.
None of these steps blocks anyone's own work; they only change which data flows through.

**Final submission checklist:** voice E2E works live · ≥ 1 live MCP web comparison shown ·
citations with private doc IDs and live links · ProofAgent scorecard + ≥ 2 failure analyses ·
`prompts/` complete and mapped to nodes · `.env.example` complete · `make` targets work from a fresh
clone · every `docs/*.md` filled · no local model anywhere.

## 7. How we collaborate (git)

- `main` must always pass `make test`. Nobody pushes to `main` directly; everything goes through a PR.
- Branch names: `<letter>/<topic>`, e.g. `a/hybrid-search`, `b/web-cache`, `c/router-node`.
- Small PRs, at least **1 approving review**; Leo Liu (integration lead) reviews anything touching the shared layer.
- **Changing one of the five interfaces** (or a model in `schemas.py` they use) needs approval from
  its owner, its consumers, and Leo Liu. Adding an optional field is fine; renaming or removing one breaks a teammate.
- Rebase on `main` often (`git pull --rebase origin main`).
- Never commit `.env`, API keys, `data/processed/`, `data/index/`, `logs/`, or large audio. All of these are gitignored.

## 8. Decisions to make at kickoff

1. **Letters → people**, and add everyone as GitHub collaborators.
2. **Catalog slice.** Recommended: Toys & Games + Baby Products, plus uncategorized rows that carry a
   manufacturer-recommended age (a "kids' store"; the final catalog has 7,495 products). Alternative: index all 10k, with category as a filter.
3. **API providers and keys:** the LLM (`LLM_MODEL`), embeddings (`EMBEDDING_MODEL`; Anthropic has none, so
   e.g. OpenAI), ASR/TTS (ElevenLabs in the final system; OpenAI is an alternative), web search (Serper, which has a shopping endpoint with prices), optional reranker (Cohere). Decide who pays for which key, and whether keys are shared.
4. The internal deadline and a weekly integration slot.
