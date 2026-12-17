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

**Layer 2 — Keyword triggers.** A set of `strat_triggers` (architect, refactor, surgery, multi-file, diagnose, root cause, strategy, design, ansible, playbook, systemd) forces STRATEGY. A set of `tool_triggers` (hardware, ram, status, health, scan, check, temp, uptime, inventory, search, rag, wiki, log, restart, deploy, git, gpu, etc.) forces CODE.

**Layer 3 — Short-prompt heuristic.** If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.

**Layer 4 — LLM fallback.** The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. If the LLM call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It operates in two phases:

**Phase 1 — Candidate selection.** The `_top_candidates()` function performs a lightweight keyword-stem match against the `REGISTRY` (tool registry). It extracts meaningful words (≥ 3 chars, stop-word filtered), stems them to 5 characters, and scores each tool by name/description overlap. Current-prompt stems score 3× (name) or 2× (description); context stems score 1×. The top 8 candidates are returned.

**Phase 2 — LLM classification.** The gate prompt instructs the 3B model to output strict JSON with four fields:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | REASONING / ACTION_AVAILABLE / ACTION_MISSING | Does the prompt need tools? |
| `matched_tools` | list of tool names | Which tools apply |
| `mutating` | bool | Will state be changed? |
| `missing_capability` | string or null | What's unavailable |

**Hard-coded overrides** bypass the LLM for known patterns: incident-related keywords (lesson, OOM, status=9, root cause) auto-match `rag_search`, `read_file`, and `grep_repo`. Tool-creation flows detect `create_tool` cues and confirmation phrases from previous assistant messages.

The `_get_router_model()` function queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Files are redacted via `redact_text()` before indexing.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or new/deleted files) are sent to the Qdrant `/index` endpoint. A `reset=True` flag forces a full rebuild. Deleted files are detected by comparing previous hash keys against current ones.

Wiki documents are collected by SSH-ing into `WIKI_HOST` and running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files.

### history_budget.py & runner.py

`history_budget.py` manages the conversation context window, trimming older messages to stay within the model's token limit. `runner.py` is the final dispatcher — it receives the tier classification and capability gate result, then routes to the appropriate model endpoint or executes matched tools in a loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Endpoint | Protocol |
|---------|----------|----------|
| Router (3B) | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant | `RAG_URL` | HTTP REST |
| OtterWiki | `WIKI_HOST` | SSH |

All URLs are defined in `config.py`. The router exposes `/chat/completions` and `/models`. Qdrant exposes `/index` for document upsert.

### Wiki Planner Integration

The `_wiki_planner.py` module watches these files for changes and triggers RAG re-indexing:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`
- `tools/` directory (for registry changes)
- `config.py`, `inventory.json`, `profile_infra.yaml`

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (context trimming)
  → runner.py (dispatch to model or tool loop)
  → [optional] rag_search → Qdrant (grounded answers)
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — GPU memory. VRAM isolation means keeping small models on GPU while offloading or swapping larger ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:29 PM EST.*
