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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE. Short prompts (≤ 4 words) with no known host or file targets default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Final fallback.** If the LLM call fails or times out (2.5 s), a second keyword pass defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines **what the system should do**:

- **`REASONING`** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **`ACTION_AVAILABLE`** — The request needs live data (scan, audit, inspect, read files, wiki, memory) **and** a matching tool exists in `REGISTRY`.
- **`ACTION_MISSING`** — The user commands an action no registered tool can perform.

The gate also sets a **`mutating`** flag (`true` only for write, save, edit, restart, deploy, create, delete, or commit intents) to gate destructive operations behind confirmation.

**Candidate matching** uses `_top_candidates()`, which scores every tool in `REGISTRY` against the prompt and prior context using stem-based keyword overlap (3 points for name matches, 2 for description matches, 1 for context-only hits). The top 8 candidates are passed to the 3B model with a structured JSON prompt that returns `intent`, `matched_tools`, `mutating`, and `missing_capability`.

**Hard-coded fast paths** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-route to `rag_search`, `read_file`, and `grep_repo`. Tool-creation flows (`create_tool`, `make a tool`) and confirmation phrases (`yes`, `confirm`, `go ahead`) are also handled deterministically.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` repo | `~/homelab-iac` (local) |
| `lab-runner` repo | `~/lab-runner` (local) |
| OtterWiki (`wiki.home`) | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is **redacted** via `redact_text()` before indexing to strip secrets.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed since the last run are re-indexed. Stale entries (files deleted or renamed) are detected and removed from the index. A `reset=True` flag forces a full rebuild.

The index endpoint is `{RAG_URL}/index`, and the RAG node label is resolved from `inventory.json` for human-readable logging.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token budget, ensuring the prompt + context never exceeds the context window of the target model. It is watched by `_wiki_planner.py` alongside the other pipeline components.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible 3B model server |
| `RAG_URL` | Qdrant vector DB (`/index` endpoint) |
| `WIKI_HOST` | OtterWiki node (SSH for doc collection) |

All three are defined in `config.py` and consumed by the pipeline scripts.

### Wiki Planner Watch List

`_wiki_planner.py` monitors these files for changes and triggers RAG re-indexing and wiki regeneration:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`
- `tools/` directory (for registry changes)

### Data Flow Summary

```
User Prompt
  → router_triage.py (CHAT / CODE / STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (trim context)
  → runner.py (dispatch to model or tool)
       └→ rag_search → Qdrant (synced by sync_rag.py)
```

The 3B model stays loaded on the control plane node at all times, handling triage and gate decisions in under 2.5 seconds. Larger models are only invoked when the tier and intent warrant it, preserving VRAM for the always-on routing layer.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU used to hold model weights and inference state. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:18 AM EST.*
