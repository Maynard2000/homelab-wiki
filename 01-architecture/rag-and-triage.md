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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also force STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) escalate to STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) route to CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or returns an unparseable response, the script falls back to a final keyword check: STRATEGY triggers win, otherwise CODE is the default.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines *what kind of action* is needed:

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — The user requests a scan, audit, check, or lookup *and* a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — The user commands an action no registered tool can perform.

The gate also sets a **`mutating`** flag (`true` only for explicit write/save/edit/restart/deploy/create/delete/commit requests) and identifies `missing_capability` when no tool matches.

**Candidate selection** uses a lightweight TF-style scorer (`_top_candidates`): it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and prior context (weight 1), then returns the top 8 tools from `REGISTRY`.

**Hard-coded fast paths** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately match `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected to resume staged tool creation via `create_tool`.

The gate calls the same `ROUTER_URL` and auto-discovers the model via `/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

`sync_rag.py` builds and incrementally updates a **Qdrant** vector index from three sources:

| Source | Path | Scope |
|--------|------|-------|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | SSH → `WIKI_HOST` | All `.md` files |

It skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive`. A **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`) enables incremental sync — only changed or new files are re-indexed. Deleted files are detected by comparing previous hashes against the current set. All document text passes through `redact_text()` before indexing to strip secrets.

Wiki documents are collected via SSH (`run_ssh`) to `WIKI_HOST`, reading from `/opt/otterwiki/app-data/repository`. The `RAG_URL` config value points to the Qdrant instance, and the node label is resolved from `inventory.json` for display.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Role |
|----------|----------|------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search & indexing |
| `WIKI_HOST` | SSH | OtterWiki repo access |

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for automated wiki regeneration. The `architecture/02-rag-and-triage.md` page watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. When any watched file changes, the planner triggers a RAG query (`capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings`) and regenerates the wiki page from the latest source files.

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `router_triage.py` assigns a tier (CHAT/CODE/STRATEGY).
3. `capability_gate.py` evaluates intent, selects candidate tools, and sets the `mutating` flag.
4. `history_budget.py` trims conversation history to fit the context window.
5. The prompt is dispatched to the appropriate model endpoint via `ROUTER_URL`.
6. If `rag_search` is matched, the query hits Qdrant via `RAG_URL` for grounded retrieval.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The first processing layer — lightweight routing/triage before any heavy model inference. |
| **VRAM** | Video Random-Access Memory — GPU memory; "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:45 AM EST.*
