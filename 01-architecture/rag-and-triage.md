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

This script classifies prompts using a **three-layer decision cascade**:

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** Two trigger sets are checked in order:

- *Strategy triggers*: `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- *Tool triggers*: `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, and others → CODE.

Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If keyword matching is inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier word. On timeout or failure, a final keyword re-check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) to produce a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": false,
  "missing_capability": null
}
```

**Intent rules:**

- **REASONING** — Purely conceptual questions, math, or coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Requests to scan, audit, check, inspect, read, or list live state *and* a matching tool exists in the registry.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate matching** uses `_top_candidates()`, which scores each tool in `REGISTRY` by stem-matching prompt words against tool names (weight 3) and descriptions (weight 2), plus context words (weight 1). The top 8 candidates are passed to the LLM for final classification.

**Hard-coded fast paths** bypass the LLM for common patterns: incident/lesson keywords trigger `rag_search` + `read_file` + `grep_repo`; wiki curation keywords trigger `curate_wiki`. Confirmation cues (`yes`, `confirm`, `go ahead`, `proceed`) are detected from previous assistant messages to handle multi-turn tool staging.

The router model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

`sync_rag.py` builds and incrementally updates the **Qdrant** vector store from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. All text passes through `redact_text()` before indexing.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from the index. A `reset=True` flag forces a full rebuild.

Wiki documents are collected via SSH (`run_ssh`) to the OtterWiki host, executing a Python one-liner that walks the repository and outputs JSON. The `WIKI_HOST` is resolved from `config.py`; if unset, wiki collection is skipped.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher that selects the model endpoint based on the tier classification and executes tool calls when `ACTION_AVAILABLE` is detected.

## 3. Deployment & Wiring

### Watched Files & Wiki Sync

The `_wiki_planner.py` module defines file watchers that trigger wiki regeneration when core pipeline files change:

- **Watched**: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- **Source files**: All of the above plus `tools/sync_rag.py`

### Key Endpoints & Configuration

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | OpenAI-compat endpoint for 3B model |
| `RAG_URL` | `config.py` | Qdrant instance for vector search |
| `WIKI_HOST` | `config.py` | SSH target for OtterWiki docs |

### Telemetry

The `telemetry_payload.py` module tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — derived from inventory metadata.

### Operational Notes

- The triage LLM call has a **2.5-second timeout**; the gate model discovery uses a **2.0-second timeout**. Both degrade gracefully to keyword-based fallbacks.
- `sync_rag` SSH calls to the wiki host use a **12-second timeout** with a **

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:35 AM EST.*
