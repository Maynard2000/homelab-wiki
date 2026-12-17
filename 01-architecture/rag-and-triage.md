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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-oriented keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no keyword rule fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or times out (2.5 s), the script falls back to a keyword re-check; anything unmatched defaults to **CODE**.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines *what kind of action* is needed:

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — The request requires scanning, auditing, reading, or listing live state, and a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — The user commands an action no registered tool can perform.

The gate also sets a **`mutating`** flag (true only for explicit write/save/edit/restart/deploy/create/delete/commit requests) so the runner can enforce confirmation gates before destructive operations.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring loop: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context words (weight 1), then returns the top *k* = 8 tools from `REGISTRY`.

**Hard-coded fast paths** exist for common patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo` without an LLM call.

The gate model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

`sync_rag.py` rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` repo | `~/homelab-iac` (local) |
| `lab-runner` repo | `~/lab-runner` (local) |
| OtterWiki (`wiki.home`) | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is redacted via `redact_text()` before indexing.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or that are new) are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from Qdrant. A `reset=True` flag forces a full rebuild.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the tier, intent, matched tools, and budgeted context, then routes to the appropriate model endpoint or executes tool calls in a loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Endpoint | Role |
|---------|----------|------|
| `ROUTER_URL` | `:11434` (Ollama) | 3B model inference |
| `RAG_URL` | Qdrant `/index` | Vector upsert/query |
| `WIKI_HOST` | SSH :22 | OtterWiki doc retrieval |

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for automated wiki regeneration. Key watched files for this subsystem:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

When any watched file changes, the planner triggers a wiki page update using the RAG query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`, pulling in all relevant source files as context.

### Configuration Dependencies

All components import from `config.py`:

- **`ROUTER_URL`** — OpenAI-compatible endpoint for the 3B triage/gate model.
- **`RAG_URL`** — Qdrant instance URL for vector operations.
- **`WIKI_HOST`** — Hostname/IP of the OtterWiki server for SSH-based doc collection.

The `REGISTRY` (imported from `tools/__init__.py`) is the single source of truth for all available tools. `capability_gate.py` iterates it for candidate matching; `sync_rag.py` indexes tool documentation into Qdrant so `rag_search` can retrieve it at runtime.

### Telemetry

`telemetry_payload.py` tags each session with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — enabling observability into which node handled the request.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:37 AM EST.*
