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

**Layer 1 — Explicit directives.** User-supplied `@` tags override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or returns nothing parseable, the script falls back to keyword matching one final time, defaulting to CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates every prompt against the **tool registry** (`tools/REGISTRY`) to decide whether the request needs live cluster data or can be answered from model knowledge alone.

**Intent classification** produces one of three labels:

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live data.
- **ACTION_AVAILABLE** — The request needs live cluster state, files, wiki, or history, and a matching tool exists in the registry.
- **ACTION_MISSING** — The user commands an action no registered tool can perform.

**Candidate matching** (`_top_candidates`) uses a lightweight TF-style scoring function: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and from prior context (weight 1), then returns the top 8 tools. The gate prompt itself is sent to the 3B model, which outputs strict JSON with `intent`, `matched_tools`, `mutating` flag, and `missing_capability`.

**Mutation detection** is conservative: `mutating` is set to `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Hard-coded shortcuts** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected to handle multi-turn tool staging flows.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is SHA-256 hashed (first 16 hex chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries (files deleted since last sync) are removed. All text passes through `redact_text()` before indexing to strip secrets.

The index endpoint is `{RAG_URL}/index`, configured via `config.py`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible 3B model server |
| `RAG_URL` | Qdrant vector DB (`/index` for sync) |
| `WIKI_HOST` | OtterWiki node (SSH for doc collection) |

All three are defined in `config.py` and consumed by the pipeline scripts.

### File Watch & Wiki Planner

The `_wiki_planner.py` module defines a watch list for the Tier-0 architecture page: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. When any watched file changes, the planner triggers a wiki regeneration for the `architecture/02-rag-and-triage` slug, pulling in the relevant source files and a RAG query (`capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings`) for context.

### Telemetry

The `telemetry_payload.py` module tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational visibility into which tier each host serves.

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `router_triage.py` assigns a tier (CHAT / CODE / STRATEGY).
3. `capability_gate.py` evaluates intent and selects candidate tools.
4. `history_budget.py` trims conversation history to fit the context window.
5. The prompt is dispatched to the appropriate model or tool loop.
6. If `rag_search` is invoked, Qdrant returns grounded context from the synced index.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:29 AM EST.*
