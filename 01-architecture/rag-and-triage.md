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

- `@router` or `@3b` → **CHAT**
- `@14b` or `@tactician` → **CODE**
- `@32b`, `@35b`, `@strategist`, or `@think` → **STRATEGY**

**Layer 2 — Length heuristic.** Prompts ≥ 601 characters are automatically escalated to **STRATEGY**.

**Layer 3 — Keyword triggers.** Two trigger sets are checked:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others → **CODE**.

Short prompts (≤ 4 words) with no known target host or file extension default to **CHAT**.

**Layer 4 — LLM fallback.** If no heuristic fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier word. On failure, a final keyword check defaults to **STRATEGY** or **CODE**.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON decision:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "short phrase or null"
}
```

**Intent classification rules:**

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Requests to scan, audit, check, verify, inspect, read, or list live state *and* a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an external action no tool can perform.

**Candidate matching** (`_top_candidates`) uses a stem-based scoring algorithm: prompt words (≥ 3 chars, stop-word filtered) are stemmed to 5 characters and scored against tool names (weight 3) and descriptions (weight 2). Context words from previous turns score 1. The top 8 candidates are passed to the LLM for final intent classification.

**Special fast-paths** bypass the LLM:

- Incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`.
- Tool creation cues (`make a tool`, `scaffold a tool`) and confirmation flows (`yes`, `confirm`, `go ahead`) are detected from previous assistant messages.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or new/deleted files) are re-indexed. A `reset=True` flag forces a full rebuild.

**File filtering:**

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Skipped files:** `inventory.json`, `static/sw.js`

All collected text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py & runner.py

`history_budget.py` manages the conversation context window, trimming older messages to stay within the model's token limit. `runner.py` is the final dispatcher — it receives the tier classification and gate decision, selects the appropriate model endpoint, and executes the prompt or tool call.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines file-watch mappings that trigger wiki regeneration when core pipeline files change:

| Watched Files | Wiki Slug |
|---------------|-----------|
| `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py` | `architecture/02-rag-and-triage.md` |
| `tools/` directory | `tools/03-tool-registry.md` |

### Configuration Dependencies

- **`ROUTER_URL`** — imported from `config.py`; points to the OpenAI-compatible inference endpoint serving `qwen2.5-3b-instruct`.
- **`RAG_URL`** — imported from `config.py`; points to the Qdrant instance. The `_rag_node_label()` function resolves the hostname from `inventory.json` for display.
- **`WIKI_HOST`** — imported from `config.py`; SSH target for OtterWiki document collection.
- **`REGISTRY`** — imported from `tools/`; the canonical tool registry mapping tool names to metadata (description, handler).

### Telemetry

The `telemetry_payload.py` module tags nodes with role badges (`CONTROL PLANE` for master, `WORKER` for others) based on inventory metadata, enabling observability across

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:47 PM EST.*
