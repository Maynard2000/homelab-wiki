# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the **Tier-0 intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **VRAM isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

## 2. Configuration & Components

### router_triage.py — Tier Classification

This script classifies prompts using a **multi-layer decision cascade**:

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A `strat_triggers` tuple (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`) forces STRATEGY. A `tool_triggers` tuple (`hardware`, `ram`, `status`, `health`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `restart`, `gpu`, etc.) forces CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or returns nothing, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster actions:

- **`_get_router_model()`** queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct`.
- **`_top_candidates(prompt, context, k=8)`** performs a lightweight TF-style match against the `REGISTRY` dictionary. It tokenizes the prompt and context, strips stopwords, applies 5-char stemming, and scores each tool by name/description overlap. The top 8 candidates are passed to the LLM.
- **`evaluate_capability_gate()`** sends a structured JSON prompt to the router model, requesting classification into one of three intents:
  - `REASONING` — conceptual questions needing no live data.
  - `ACTION_AVAILABLE` — requires a tool that exists in the registry.
  - `ACTION_MISSING` — requires a capability no tool provides.
- It also sets a `mutating` boolean (true only for write/save/edit/restart/deploy/create/delete/commit) and a `missing_capability` phrase.

**Hardcoded fast-paths** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`. Tool-creation confirmation cues (`yes`, `confirm`, `go ahead`) are detected from `prev_assistant` context.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `qdrant_storage` are skipped. Each document is redacted via `redact_text()` before indexing.

Incremental updates use a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`). On each run, only files whose digest changed are re-indexed; stale entries (files deleted since last sync) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

The `RAG_INDEX_URL` (`{RAG_URL}/index`) is the Qdrant endpoint that receives embedding payloads.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compat LLM (3B triage/gate) |
| `RAG_URL` | Qdrant vector DB |
| `WIKI_HOST` | OtterWiki SSH target |

### Wiki Planner Integration

The `_wiki_planner.py` module defines a **watch-based regeneration** system. The `architecture/02-rag-and-triage.md` page watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. When any watched file changes, the planner re-generates the wiki page using the listed source files and a RAG query (`capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings`).

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `classify_tier()` assigns CHAT/CODE/STRATEGY.
3. `evaluate_capability_gate()` determines intent and matched tools.
4. `history_budget.py` trims conversation history to fit the context window.
5. If `ACTION_AVAILABLE`, matched tools execute (including `rag_search` against Qdrant).
6. Response is returned to the user.

The `telemetry_payload.py` module tags each session with a `role_badge` (`CONTROL PLANE` for master nodes, `WORKER` otherwise), ensuring observability across the cluster.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **VRAM** | Video RAM — GPU memory; "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **TF** | Term Frequency — a simple scoring method counting keyword occurrences

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:40 AM EST.*
