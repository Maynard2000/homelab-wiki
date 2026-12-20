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

**Layer 1 — Explicit directives.** User-supplied `@` tags override all logic: `@router` / `@3b` → CHAT, `@14b` / `@tactician` → CODE, `@32b` / `@35b` / `@strategist` / `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On timeout or error, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt needs live cluster data or tool execution. It uses a **GPT-style prompt** that asks the 3B model to return strict JSON:

```json
{"intent": "REASONING"|"ACTION_AVAILABLE"|"ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

**Intent categories:**

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live data.
- **ACTION_AVAILABLE** — Request to scan, audit, check, or inspect live state where a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The function `_top_candidates()` performs a lightweight keyword-stem match against the tool registry (up to 8 candidates), scoring name matches at 3× and description matches at 2×. This pre-filters tools before the LLM call, keeping the prompt small.

**Hard-coded fast paths** bypass the LLM entirely: prompts containing `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected for staged tool creation flows.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is SHA-256 hashed (first 16 chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries (deleted files) are removed. All text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token budget, ensuring the runner never exceeds context limits. It is watched by `_wiki_planner.py` alongside the other core pipeline files.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible 3B model server |
| `RAG_URL` | Qdrant vector DB (`/index` endpoint) |
| `WIKI_HOST` | OtterWiki node (SSH for doc pull) |

All three are defined in `config.py` and consumed by the pipeline scripts.

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for automatic wiki regeneration:

- **Tier-0 pipeline page** watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`.
- **Tool registry page** watches: `tools/` directory.

When any watched file changes, the planner triggers a wiki page rebuild with relevant source files and RAG queries injected as context.

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — providing operational visibility into which tier each host serves.

### Tool Registry Integration

The capability gate imports `REGISTRY` from `tools/__init__.py`. Each tool entry provides a `name` and `desc` used by `_top_candidates()` for pre-filtering. The registry is the single source of truth for what actions the system can perform; adding a new tool automatically makes it available to the capability gate's matching logic.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. VRAM isolation means keeping small models on GPU while offloading or swapping larger ones. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt so the LLM answers with grounded, factual context. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the R

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:29 PM EST.*
