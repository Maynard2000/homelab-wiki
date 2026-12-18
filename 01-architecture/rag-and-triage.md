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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `rag`, `wiki`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call fails or times out (2.5 s), strategy keywords are re-checked; otherwise the default is CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines *what kind of action* is needed:

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — The request requires scanning, auditing, checking, or reading live state, and a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — The user commands an external action no registered tool can perform.

The gate also sets a **`mutating`** flag (true only for explicit write, save, edit, restart, deploy, create, delete, or commit requests) and identifies any `missing_capability`.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring approach: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and from prior context (weight 1), then returns the top 8 tools from `REGISTRY`.

**Hard-coded fast paths** bypass the LLM for known patterns — e.g., incident/OOM/root-cause queries auto-match `rag_search`, `read_file`, and `grep_repo`; wiki curation requests auto-match `curate_wiki`.

The gate model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

`sync_rag.py` builds and incrementally updates the **Qdrant** vector store from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local file scan |
| lab-runner | `~/lab-runner` | Local file scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. All text passes through `redact_text()` before indexing.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed; stale entries (deleted files) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

Wiki documents are collected by SSH-ing into `WIKI_HOST` and running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the tier, intent, matched tools, and budgeted context, then routes to the appropriate model endpoint or executes tool calls in a loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compat LLM (3B triage/gate) |
| `RAG_URL` | Qdrant vector DB |
| `WIKI_HOST` | OtterWiki (SSH for doc sync) |

All three are defined in `config.py`. `ROUTER_URL` must expose `/models` and `/chat/completions`. `RAG_URL` must expose `/index` for document upsert.

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **file-watch map** that triggers wiki page regeneration when source files change. Key watched files for this subsystem:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`
- `tools/` directory (for registry changes)

When any watched file changes, the planner regenerates the corresponding wiki page by reading the listed source files and issuing a RAG query for additional context.

### Execution Flow

```
User Prompt
  → router_triage.classify_tier()     # CHAT / CODE / STRATEGY
  → capability_gate.evaluate_capability_gate()  # intent + tools
  → history_budget (trim context)
  → runner.py dispatch               # model or tool loop
  → sync_rag.py (background index)   # Qdrant upsert
```

The triage and gate calls are synchronous and fast (≤ 2.5 s timeout each). RAG sync runs as a separate tool invocation, not in the critical path.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:15 AM EST.*
