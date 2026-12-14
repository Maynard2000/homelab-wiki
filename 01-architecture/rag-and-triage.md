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

**Layer 2 — Keyword heuristics.** Two trigger lists drive fast-path classification without any model call:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, `list`, and others.

Short prompts (≤ 4 words) that contain no known host or file targets are classified as CHAT.

**Layer 3 — Model fallback.** If heuristics don't resolve, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires **live cluster actions** or is purely **reasoning**. It returns a structured JSON object:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | What the prompt needs |
| `matched_tools` | list of tool names | Tools from `REGISTRY` that can help |
| `mutating` | `true` / `false` | Whether the action writes/deploys |
| `missing_capability` | string or `null` | What's needed but unavailable |

**Candidate matching** (`_top_candidates`) uses a lightweight TF-style scoring: prompt words are stemmed to 5 characters, matched against tool names and descriptions from `REGISTRY`, with name matches weighted 3× over description matches. The top 8 candidates are passed to the model for final classification.

**Special fast-paths** exist for:
- **Tool creation flows** — cues like "make a tool" or "create a tool" trigger `create_tool` staging.
- **Incident/lesson queries** — keywords like `lesson`, `oom`, `incident`, `root cause` auto-match `rag_search`, `read_file`, `grep_repo`.
- **Wiki curation** — `curate_wiki` tool is matched when available and relevant keywords appear.

The gate model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The [RAG](/glossary#rag) sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` remote | SSH + Python script |

**Incremental updates** are achieved via SHA-256 hash caching in `~/.cache/raphael_rag_hashes.json`. Only files whose content hash changed are re-indexed. Deleted files are detected by comparing previous hashes against current ones.

**File filtering:**
- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Excluded files:** `inventory.json`, `static/sw.js`

All collected text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.

Wiki documents are collected by SSH-ing into `WIKI_HOST` and running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files, returning JSON over stdout.

### history_budget.py & runner.py

`history_budget.py` manages the conversation context window, trimming older messages to stay within the model's token limit. `runner.py` is the top-level dispatcher that orchestrates the full pipeline: triage → capability gate → budget → model/tool execution.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **file-watch manifest** that maps source files to wiki pages. The architecture page (`architecture/02-rag-and-triage.md`) watches:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

When any watched file changes, the wiki planner triggers regeneration of the corresponding documentation page.

### Key Configuration Values

| Config Key | Source | Purpose |
|------------|--------|---------|
| `ROUTER_URL` | `config.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `config.py` | Qdrant server base URL |
| `WIKI_HOST` | `config.py` | Remote host for OtterWiki repo |

### Network Endpoints

- **`ROUTER_URL/models`** — Model discovery (GET, 2s timeout)
- **`ROUTER_URL/chat/completions`** — Triage classification (POST, 2.5s timeout)
- **`RAG_URL/index`** — Qdrant index endpoint for document upserts
- **SSH to `WIKI_HOST`** — Remote wiki file collection (12s timeout, 4

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:33 AM EST.*
