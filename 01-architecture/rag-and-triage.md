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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also force STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) escalate to STRATEGY. Tool keywords (`hardware`, `ram`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) route to CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or returns an unrecognised word, the script falls back to keyword matching and defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines *what kind of action* is needed:

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — The user requests a scan, audit, check, or read of live state, and a matching tool exists in the registry.
- **ACTION_MISSING** — The user commands an action no registered tool can perform.

The gate also sets a **`mutating`** flag (`true` only for explicit write/save/edit/restart/deploy/create/delete/commit requests) and populates `matched_tools` from the `REGISTRY`.

**Candidate selection** uses a lightweight TF-style scorer (`_top_candidates`): it extracts stemmed keywords from the prompt and prior context, scores each tool's name and description, and returns the top 8 matches. This avoids expensive embedding lookups at gate time.

**Hardcoded fast-paths** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately match `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected to handle multi-turn tool-approval flows.

The gate sends its structured prompt to the same `ROUTER_URL` model, requesting strict JSON output with keys: `intent`, `matched_tools`, `mutating`, and `missing_capability`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is redacted via `redact_text()` before indexing.

**Incremental updates** are achieved by caching SHA-256 hashes (truncated to 16 chars) in `~/.cache/raphael_rag_hashes.json`. On each run, only files whose digest changed are re-indexed; stale entries (files deleted since last sync) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

The index endpoint is derived from `RAG_URL` (configured in `config.py`), and the wiki host is resolved to a human-readable label via `inventory.json`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` (`/chat/completions`, `/models`) | 3B triage/gate model |
| `RAG_URL` (`/index`) | Qdrant vector store |

### Watched Files & Wiki Planner

The `_wiki_planner.py` module defines which files trigger wiki regeneration. For the **Tier-0 architecture page** (`architecture/02-rag-and-triage.md`), the watched set includes:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

Changes to any of these files signal that the architecture documentation should be re-planned and re-synced.

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational context that the capability gate can reference during triage.

### Integration Flow

1. User prompt arrives at `runner.py`.
2. `router_triage.py` assigns a tier (CHAT/CODE/STRATEGY).
3. `capability_gate.py` evaluates intent and selects tools.
4. `history_budget.py` trims conversation history to fit the context window.
5. `runner.py` dispatches to the appropriate model or executes matched tools.
6. `sync_rag.py` runs periodically (or on demand) to keep the Qdrant index current.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory so large models aren't competing for space. |
| **RAG** |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:23 AM EST.*
