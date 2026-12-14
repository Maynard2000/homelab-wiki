# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the **Tier-0 intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **VRAM isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

The pipeline flows through four sequential components:

1. **`router_triage.py`** — Classifies prompts into three tiers: **CHAT**, **CODE**, or **STRATEGY**.
2. **`capability_gate.py`** — Determines intent, matches candidate tools, and flags mutating operations.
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

This script classifies prompts using a **three-layer decision cascade**:

**Layer 1 — Explicit directives.** User-supplied `@` tags override all heuristics:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword heuristics.** Two trigger lists are checked in order:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `node`, `gpu`, and others.

Short prompts (≤ 4 words) that contain no known target hostnames or file extensions default to CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. If the LLM call fails, a final keyword re-check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | Whether tools are needed |
| `matched_tools` | list of tool names | Candidate tools selected |
| `mutating` | `true` / `false` | Write/deploy/delete flagged |
| `missing_capability` | string or `null` | What's unavailable |

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scorer: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and from prior context (weight 1), then returns the top 8 tools.

**Special-case short-circuits** fire before the LLM call:

- If `rag_search` is registered and the prompt contains incident-related keywords (`lesson`, `oom`, `incident`, `root cause`), it auto-matches `rag_search`, `read_file`, `grep_repo`.
- Tool creation flows (`create_tool`, `make a tool`) and confirmation patterns (`yes`, `confirm`, `go ahead`) are detected from the previous assistant message.

The model name is resolved dynamically from `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` remote | SSH + Python collector |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. `inventory.json` and `static/sw.js` are explicitly excluded.

**Incremental updates** use a SHA-256 hash cache stored at `~/.cache/raphael_rag_hashes.json`. On each run, only files whose digest has changed (or new/deleted files) are sent to the Qdrant `/index` endpoint. A `reset=True` flag forces a full re-index. All document text passes through `redact_text()` before indexing to strip secrets.

Wiki documents are collected by SSH-ing into `WIKI_HOST` and running an inline Python script that walks `/opt/otterwiki/app-data/repository` for `.md` files.

### history_budget.py & runner.py

`history_budget.py` manages the conversation context window, trimming older messages to stay within the model's token limit. `runner.py` is the final dispatcher — it receives the tier classification and gate verdict, selects the appropriate model endpoint, and executes the prompt (with or without tool calls).

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **file watcher** for the architecture page (`architecture/02-rag-and-triage.md`). It monitors these files for changes and triggers wiki regeneration:

`capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

The planner also references source files from `RUNNER_DIR` and `IAC_DIR` (homelab-iac), including `inventory.json`, `profile_infra.yaml`, and `config.py`.

### Key Endpoints & Config

| Config Key | Purpose |
|------------|---------|
| `ROUTER_URL` | OpenAI-compatible endpoint for 3B triage/gate model |
| `RAG_URL` | Qdrant server base URL (`/index` for sync) |
| `WIKI_HOST` | Remote hostname for OtterWiki SSH collection |

### Data Flow Summary

```
User Prompt
  → router_triage.py (CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (context trim)
  → runner.py (dispatch to model/tool)
```

RAG runs independently: `sync_rag.py` → hash-diff → Qdrant `/index` endpoint, keeping the vector store current for `rag_search` tool calls.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:12 AM EST.*
