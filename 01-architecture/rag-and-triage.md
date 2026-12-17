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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all heuristics:

- `@router` / `@3b` → **CHAT**
- `@14b` / `@tactician` → **CODE**
- `@32b` / `@35b` / `@strategist` / `@think` → **STRATEGY**

**Layer 2 — Length heuristic.** Prompts ≥ 601 characters auto-escalate to **STRATEGY**.

**Layer 3 — Keyword triggers.** Two trigger lists are checked in order:

- *Strategy triggers:* `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- *Tool triggers:* `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, and others → **CODE**.

**Layer 4 — LLM fallback.** If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first occurrence of `CHAT`, `CODE`, or `STRATEGY`. On timeout or error, the function falls back to keyword-only classification.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name", ...],
  "mutating": true | false,
  "missing_capability": "short phrase or null"
}
```

**Candidate selection** (`_top_candidates`) uses a stem-matching algorithm: prompt words (≥ 3 chars, stop-words removed) are stemmed to 5 characters and scored against tool names (weight 3) and descriptions (weight 2). Context words from prior turns score weight 1. The top 8 candidates are passed to the LLM.

**Intent rules:**

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Request to scan, audit, check, inspect, read, or list live state AND a matching tool exists.
- **ACTION_MISSING** — User commands an external action no tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Fast-path overrides** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`, `proceed`) are detected from `prev_assistant` text to handle multi-turn tool staging.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

**Incremental sync** uses SHA-256 hashes (first 16 chars) cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from the index.

**File filtering:** Only `.md`, `.yaml`, `.yml`, `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are excluded. All text passes through `redact_text()` before indexing.

The wiki collection runs a remote Python one-liner over SSH against `/opt/otterwiki/app-data/repository`, collecting all `.md` files as JSON.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | Triage + gate LLM calls |
| `RAG_URL` | HTTP (Qdrant API) | Vector index CRUD |
| `WIKI_HOST` | SSH | Remote wiki doc collection |

### Wiki Planner Integration

The `_wiki_planner.py` module defines which source files to read and which files to **watch** for changes. The `architecture/02-rag-and-triage.md` page watches:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

When any watched file changes, the planner triggers a wiki regeneration cycle, ensuring documentation stays in sync with code.

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — providing operational context for monitoring dashboards.

### Execution Flow Summary

1. User prompt arrives at `runner.py`.
2. `router_triage.py` assigns a tier (CHAT/CODE/STRATEGY).
3. `capability_gate.py` evaluates intent and selects candidate tools.
4. `history_budget.py` trims conversation history to fit the context window.
5. `runner.py` dispatches to the appropriate model or executes matched tools.
6. If `rag_search` is invoked, Qdrant returns grounded context from the vector index maintained by `sync_rag.py`.

## Learning Corner: Acronyms (TL

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:56 PM EST.*
