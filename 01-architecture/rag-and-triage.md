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
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others.

Short prompts (≤ 4 words) that contain no known hostnames or file extensions default to CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On timeout or failure, the function falls back to a keyword-only STRATEGY/CODE decision.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | Whether tools are needed and available |
| `matched_tools` | list of tool names | Candidate tools selected |
| `mutating` | `true` / `false` | Whether the action writes/deploys |
| `missing_capability` | string or `null` | What's unavailable if ACTION_MISSING |

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring algorithm: it extracts stemmed words (first 5 chars for words ≥ 6 chars), strips stop words, and scores each tool's name + description against the prompt (weight 3) and prior context (weight 2). The top 8 candidates are passed to the LLM for final classification.

**Special-case shortcuts** bypass the LLM for known patterns:

- Incident/lesson keywords (`oom`, `status=9`, `root cause`) → auto-match `rag_search`, `read_file`, `grep_repo`.
- Wiki curation keywords → auto-match `curate_wiki`.
- Tool creation flows (`create_tool`) are detected via `prev_assistant` context cues like `"via create_tool if you confirm"`.

The gate model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

`sync_rag.py` rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. `inventory.json` and `static/sw.js` are explicitly excluded.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from the index. A `reset=True` flag forces a full rebuild.

All document text passes through `redact_text()` before indexing, ensuring secrets are stripped from the vector store.

Wiki documents are collected by SSH-ing into `WIKI_HOST` and running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files, returning JSON over stdout.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for the architecture page:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

When any watched file changes, the wiki planner triggers a regeneration of the `architecture/02-rag-and-triage.md` page, pulling in the latest source files and RAG context.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible LLM endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant server base URL |
| `WIKI_HOST` | `sync_rag.py` | Remote OtterWiki host for SSH doc collection |

### Network Endpoints

- **`ROUTER_URL/models`** — Model discovery (GET, 2s timeout).
- **`ROUTER_URL/chat/completions`** — Triage classification (POST, 2.5s timeout).
- **`RAG_URL/index`** — Qdrant index endpoint for document upsert/delete.
- **SSH to `WIKI_HOST`** — Remote wiki file collection (12s timeout, 4s connect timeout).

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` of `"CONTROL PLANE"` (master) or `"WORKER"`, providing operational context for the routing layer.

## Learning Corner: Acronyms (TLAs) & Key Concepts

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:14 PM EST.*
