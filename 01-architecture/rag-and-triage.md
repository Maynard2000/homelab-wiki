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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all other logic:

- `@router` or `@3b` → **CHAT**
- `@14b` or `@tactician` → **CODE**
- `@32b`, `@35b`, `@strategist`, or `@think` → **STRATEGY**

**Layer 2 — Length heuristic.** Prompts ≥ 601 characters are automatically escalated to **STRATEGY**.

**Layer 3 — Keyword triggers.** Two trigger lists are checked in order:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others → **CODE**.

Short prompts (≤ 4 words) with no known target host or file extension default to **CHAT**.

**Layer 4 — LLM fallback.** If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On failure, a final keyword check defaults to **STRATEGY** or **CODE**.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster interaction:

- **`REASONING`** — Purely conceptual, math, or standalone coding help needing no live data.
- **`ACTION_AVAILABLE`** — Request to scan, audit, check, inspect, or read live state **and** a matching tool exists in `REGISTRY`.
- **`ACTION_MISSING`** — User commands an action no registered tool can perform.

The gate also sets a **`mutating`** flag (true only for explicit write/save/edit/restart/deploy/create/delete/commit requests) and identifies `missing_capability` when no tool matches.

**Candidate matching** (`_top_candidates`) uses a lightweight TF-style scorer: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 tools from `REGISTRY`.

**Hard-coded shortcuts** exist for common patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`.

The gate model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed; stale entries (deleted files) are removed. Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`. Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. All text passes through `redact_text()` before indexing.

### _wiki_planner.py — Watch & Regeneration

The wiki planner defines **file watchers** that trigger regeneration when source files change. Key watched files for this subsystem: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`. The planner maps each wiki slug to its relevant source files and a `rag_query` for context retrieval.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Role |
|----------|----------|------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B triage/gate model |
| `RAG_URL` | HTTP (Qdrant API) | Vector search index |
| `WIKI_HOST` | SSH | OtterWiki repo access |

All three are defined in `config.py` and consumed by the respective modules.

### File Layout

```
lab-runner/
├── router_triage.py      # Tier classification
├── capability_gate.py    # Intent + tool matching
├── history_budget.py     # Context window management
├── runner.py             # Prompt dispatch
├── web.py                # Web interface
├── config.py             # ROUTER_URL, RAG_URL, WIKI_HOST
├── tools/
│   ├── sync_rag.py       # Qdrant index sync
│   └── _wiki_planner.py  # Wiki regeneration triggers
└── inventory.json        # Node hostnames/IPs
```

### RAG Sync Execution

`sync_rag.py` is invoked as a tool call (`sync_rag`) from the runner. It accepts a `reset` flag for full rebuilds. The Qdrant index endpoint is `{RAG_URL}/index`. Wiki documents are fetched via SSH using `run_ssh()` with a 12-second timeout and 4-second connect timeout.

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags the node role as `CONTROL PLANE` (master) or `WORKER` based on the `is_master` flag, providing operational visibility into which node is executing the pipeline.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:25 AM EST.*
