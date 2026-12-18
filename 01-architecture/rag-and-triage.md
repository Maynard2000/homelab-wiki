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

| Mention | Tier |
|---------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

**Layer 2 — Length heuristic.** Prompts ≥ 601 characters auto-escalate to STRATEGY.

**Layer 3 — Keyword triggers.** Two trigger lists are checked in order:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others — these map to CODE.

Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 4 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate evaluates **what the prompt actually needs**:

- **`REASONING`** — Purely conceptual, math, or standalone coding help. No live cluster data, repo scan, wiki, or memory lookup required.
- **`ACTION_AVAILABLE`** — The request needs live data (scan, audit, check, inspect, read, list) **and** a matching tool exists in `REGISTRY`.
- **`ACTION_MISSING`** — The user commands an action no registered tool can perform.

The gate also sets a **`mutating`** flag — `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring function against the `REGISTRY`:

1. Tokenize the prompt and prior context, stripping stop words.
2. Stem words ≥ 6 chars to their first 5 characters.
3. Score each tool: +3 for a stem match in the tool name, +2 in the description; +1 for context-only matches.
4. Return the top **k=8** candidates with descriptions truncated to 110 chars.

The gate prompt instructs the 3B model to output strict JSON with `intent`, `matched_tools`, `mutating`, and `missing_capability`.

**Fast-path overrides** bypass the LLM for known patterns — e.g., prompts containing `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes (first 16 hex chars) cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Stale entries (files deleted since last sync) are detected and removed.

**Filtering rules:**

- Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`.
- Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- Explicitly excluded: `inventory.json`, `static/sw.js`.
- All text passes through `redact_text()` before indexing.

The index endpoint is `{RAG_URL}/index`. A `reset=True` flag forces a full rebuild.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compat API for 3B triage/gate model |
| `RAG_URL` | Qdrant vector DB (`/index` for sync) |
| `WIKI_HOST` | OtterWiki node (SSH for doc collection) |

All three are defined in `config.py` and consumed by the respective modules.

### Wiki Planner Integration

`_wiki_planner.py` orchestrates wiki page generation. It watches the core pipeline files — `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py` — and triggers regeneration when any change. The planner maps each wiki slug to its source files, a RAG query string, and a watch list, ensuring documentation stays in sync with code.

### Telemetry

`telemetry_payload.py` tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — providing operational context for monitoring dashboards.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool candidates)
  → history_budget.py (context window trim)
  → runner.py (dispatch to model or tool)
  → [optional] rag_search → Qdrant (synced by sync_rag.py)
```

The entire Tier-0 stack runs on the 3B

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:45 AM EST.*
