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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A curated trigger list maps to tiers:

| Tier | Example Triggers |
|------|-----------------|
| STRATEGY | architect, refactor, ansible, playbook, systemd |
| CODE | hardware, status, scan, deploy, git, gpu, rag |
| CHAT | ≤ 4 words with no known host/file targets |

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** On LLM timeout or failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster actions. It uses a **candidate-matching** approach:

- **`_top_candidates(prompt, context, k=8)`** performs stem-based keyword scoring against every tool in `REGISTRY`. Current-prompt stems score 3× in tool names and 2× in descriptions; context stems score 1×. The top 8 candidates are passed to the LLM.
- **`GATE_PROMPT`** instructs the 3B model to return strict JSON with four fields: `intent`, `matched_tools`, `mutating`, and `missing_capability`.
- **Intent classes:** `REASONING` (no live data needed), `ACTION_AVAILABLE` (tool match found), `ACTION_MISSING` (no tool can fulfill the request).
- **Mutation flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The gate also includes **hard-coded fast paths** — for example, prompts mentioning "lesson", "incident", or "root cause" immediately route to `rag_search`, `read_file`, and `grep_repo` without an LLM call.

The router model name is discovered dynamically via `GET {ROUTER_URL}/models`, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|--------------|
| homelab-iac | `~/homelab-iac` (local repo) |
| lab-runner | `~/lab-runner` (local repo) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is SHA-256 hashed (first 16 chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are sent to the Qdrant `/index` endpoint (`RAG_URL`). Stale entries (files deleted from source) are detected and removed. All text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the triage tier, capability gate result, and budgeted context, then routes to the appropriate model endpoint or executes matched tools in a loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Purpose |
|----------|---------|
| `ROUTER_URL` | OpenAI-compatible API for 3B triage/gate model |
| `RAG_URL` | Qdrant vector DB (`/index` for sync) |
| `WIKI_HOST` | OtterWiki node (SSH for doc collection) |

All endpoints are defined in `config.py` and consumed by the pipeline scripts.

### Wiki Planner Integration

`_wiki_planner.py` orchestrates wiki page generation. It watches the core pipeline files (`capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`) and triggers regeneration when any change is detected. Each wiki page entry specifies a `rag_query` for context retrieval, a list of source `files`, and a `watch` list for change detection.

### Telemetry

`telemetry_payload.py` tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational visibility into which tier-0 components run where.

### File Watch & Regeneration

The wiki planner's `watch` arrays ensure that edits to any pipeline script automatically flag the corresponding wiki page for regeneration, keeping documentation in sync with code.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|-----------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt so the LLM answers from real data. |
| **Qdrant** | An open-source vector database that stores document embeddings and supports similarity search. |
| **Tier-0** | The first processing layer — lightweight routing/triage before any heavy model runs. |
| **3B / 14B / 32B** | Parameter counts (billions) of a language

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:56 PM EST.*
