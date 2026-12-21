# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the [Tier-0](/glossary#tier-0) intelligence layer of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

The pipeline flows through four sequential components:

1. **`router_triage.py`** — Classifies prompts into three tiers: **CHAT**, **CODE**, or **STRATEGY**.
2. **`capability_gate.py`** — Determines intent (`REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING`), matches candidate tools from the registry, and flags mutating operations.
3. **`history_budget.py`** — Manages context window size to stay within token limits.
4. **`runner.py`** — Dispatches the prompt to the appropriate model or tool.

A parallel **RAG pipeline** (`sync_rag.py` → Qdrant) maintains a vector index of homelab documentation, wiki pages, and repo files, enabling `rag_search` tool calls for grounded answers.

### Key Design Decisions

| Component | Model | Purpose |
|-----------|-------|---------|
| Triage | `qwen2.5-3b-instruct` | Fast tier classification |
| Capability Gate | `qwen2.5-3b-instruct` | Intent + tool matching |
| Reasoning | 14B / 32B+ (routed) | Task execution |

Both `router_triage.py` and `capability_gate.py` share the `ROUTER_URL` endpoint, which is OpenAI-compatible (`/chat/completions` and `/models`). This minimizes routing overhead by reusing a single lightweight model instance.

---

## 2. Configuration & Components

### router_triage.py — Tier Classification

This script classifies every incoming prompt into one of three tiers using a layered strategy:

**Tier 1 — Explicit directives.** User-supplied `@`-mentions override all logic:

| Mention | Tier |
|---------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

**Tier 2 — Keyword heuristics.** Prompts ≥ 601 characters auto-escalate to STRATEGY. A `strat_triggers` tuple catches architecture, Ansible, systemd, and multi-file surgery keywords. A `tool_triggers` tuple catches hardware, status, scan, deploy, git, and inventory keywords for CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Tier 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. If the LLM call fails or times out (2.5 s), a final keyword fallback defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **Tool Registry** (`REGISTRY` imported from `tools/`). It produces a JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": false,
  "missing_capability": null
}
```

**[Intent](/glossary#intent) rules:**

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — Any request to scan, audit, check, verify, inspect, read, or list live state where a tool in `REGISTRY` matches.
- **ACTION_MISSING** — User commands an external action or hardware control that no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a stem-matching algorithm: prompt words (≥ 3 chars, stop words removed) are stemmed to 5 characters and scored against tool names (weight 3) and descriptions (weight 2). Context words from previous turns score weight 1. The top 8 candidates are passed to the LLM gate prompt for final classification.

**Special-case shortcuts** bypass the [LLM](/06-learning/how-rag-works) entirely:

- Incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`.
- Wiki-related keywords auto-match `curate_wiki`.
- Tool creation flows detect `create_tool` cues and confirmation phrases (`yes`, `confirm`, `go ahead`, `stage it`) from previous assistant turns.

### Tool Registry

The `REGISTRY` dict (in `tools/`) maps tool names to metadata including `desc` (description). Tools cover SSH operations, Ansible playbooks, Docker management, wiki curation, RAG search, file reading, repo grep, and hardware discovery. The `_wiki_planner.py` module watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py` for changes to trigger wiki regeneration.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token limit, ensuring the system prompt and current turn always fit while dropping the oldest messages first.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Endpoint | Role |
|---------|----------|------|
| Router LLM | `ROUTER_URL` (from `config.py`) | OpenAI-compat `/chat/completions`, `/models` |
| Qdrant | Vector DB | RAG index for `rag_search` |

The `ROUTER_URL` is configured in `config.py` and points to the local inference server hosting `qwen2.5-3b-instruct`. Both triage and gate calls use `urllib.request` with short timeouts (2.0–2.5 s) to avoid blocking the pipeline.

### File Watch & Wiki Sync

`_wiki_planner.py` defines a watch list for the core pipeline files. When any watched file changes, the wiki planner regenerates the corresponding documentation page using a RAG query against the knowledge base. The tool registry page (`tools/03-tool-registry.md`) watches the entire `tools/` directory and injects a live tool table via `_tool_table()`.

### Model Resolution

`_get_router_model()` queries `ROUTER_URL/models` at first call, caches the result in `_ROUTER_MODEL`, and falls back to `qwen2.5-3b-instruct` if the endpoint is unreachable. This avoids repeated network calls on every prompt.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping a small model resident so large models can load/unload without contention. |
| **Tier-0** | The first processing stage; the lightweight routing/triage layer that runs before any heavy model. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt for grounded answers. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **REGISTRY** | The Python dict mapping tool names to metadata (description, handler). Central source of truth for what tools the system can invoke. |
| **REASONING** | Gate intent meaning "no live action needed" — the prompt is answered purely from model knowledge. |
| **ACTION_AVAILABLE** | Gate intent meaning "a

---
*Curated by Raphael from Git + RAG on 2026-12-21 05:30 PM EST.*
