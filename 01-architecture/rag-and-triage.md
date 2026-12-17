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

**Layer 1 — Explicit directives.** User-supplied `@` tags override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, `service`, etc.) force CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY. A 2.5-second timeout applies.

**Layer 4 — Default.** On LLM failure or timeout, a final keyword check returns STRATEGY or falls back to CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines **what the system should do**:

- **`REASONING`** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **`ACTION_AVAILABLE`** — The user requests a live action (scan, audit, check, inspect, read, list) and a matching tool exists in `REGISTRY`.
- **`ACTION_MISSING`** — The user commands an action no registered tool can perform.

The gate also sets a **`mutating`** flag (true only for explicit write/save/edit/restart/deploy/create/delete/commit requests) and populates `matched_tools` and `missing_capability`.

**Candidate selection** uses `_top_candidates()`, which scores every tool in `REGISTRY` against the prompt and prior context using stemmed keyword matching (5-char stems, stop-word filtered). The top 8 candidates are passed to the LLM for final classification via a structured JSON prompt.

**Fast-path shortcuts** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, and `grep_repo`. Tool creation confirmations (`yes`, `confirm`, `go ahead`) are detected from `prev_assistant` context.

The router model name is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. All document text passes through `redact_text()` before indexing.

**Incremental updates** use a SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`). Only files whose content digest changed since the last run are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from the index. A `reset=True` flag forces a full rebuild.

Wiki documents are collected by SSH-ing into `WIKI_HOST` and running an inline Python script that walks `/opt/otterwiki/app-data/repository` for `.md` files, returning JSON. The node label is resolved from `inventory.json` for display.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher that selects the model endpoint based on the tier and intent decisions, then executes the prompt or tool call.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible API for 3B triage/gate model |
| `RAG_URL` | Qdrant vector store for semantic search |
| `WIKI_HOST` | Remote OtterWiki instance (SSH) |

All three are defined in `config.py` and consumed by the pipeline scripts.

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for automatic wiki regeneration. The `architecture/02-rag-and-triage.md` page watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. Changes to any of these trigger a wiki rebuild with the latest source files as context.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (context trim)
  → runner.py (dispatch to model or tool)
  → [optional] rag_search → Qdrant (via sync_rag index)
```

The pipeline is designed for **low-latency routing**: the 3B model handles all triage decisions in under 3 seconds, keeping expensive GPU resources free for the 14B/32B reasoning models that only activate when needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:44 PM EST.*
