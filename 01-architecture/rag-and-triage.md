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

**Layer 1 — Explicit directives.** User-supplied `@` tags override all heuristics:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword heuristics.** Strategy triggers (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Short prompts (≤ 4 words) with no known target host or file extension resolve to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `rag`, `wiki`, `gpu`, etc.) resolve to CODE.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier word. On failure, the function defaults to STRATEGY if strategy triggers are present, otherwise CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/__init__.py`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name", ...],
  "mutating": true | false,
  "missing_capability": "description or null"
}
```

**Intent classification rules:**

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Request to scan, audit, check, inspect, or read live state AND a matching tool exists in the registry.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The `_top_candidates()` function scores tools against the prompt using **stem-matching** (first 5 characters of words ≥ 6 chars), weighting name matches at 3× and description matches at 2×. Context words from previous turns score at 1×. The top 8 candidates are passed to the LLM for final classification.

**Fast-path overrides** exist for common patterns: incident-related keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, and `grep_repo`. Tool creation flows detect `create_tool` confirmation cues from previous assistant messages.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python collector |

**Incremental sync** uses SHA-256 hashes (first 16 chars) cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Stale entries (files deleted since last sync) are detected and removed from Qdrant.

**File filtering:** Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are excluded. All text passes through `redact_text()` before indexing.

The wiki collector SSHes into `WIKI_HOST`, runs a Python one-liner to collect all `.md` files from `/opt/otterwiki/app-data/repository`, and returns JSON. A `reset=True` flag forces a full rebuild, clearing the hash cache.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list and file set, `history_budget.py` ensures the conversation context stays within the model's token limit by trimming or summarizing prior turns before dispatch.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch group** for the Tier-0 architecture page (`architecture/02-rag-and-triage.md`). It monitors these files for changes:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

When any watched file changes, the wiki planner flags the page for regeneration, ensuring documentation stays in sync with code.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible LLM endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | Remote OtterWiki host for SSH |

The `ROUTER_URL` is queried at `/models` to auto-detect the served model name, falling back to `qwen2.5-3b-instruct` if unreachable. The `RAG_URL` is parsed to resolve the node label from `inventory.json` for telemetry.

### Telemetry Integration

The `telemetry_payload.py` module tags the master node with `role_badge: "CONTROL PLANE"`, reflecting that the Tier-0 routing pipeline runs on the control plane node. Worker nodes are labeled `"WORKER"

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:50 AM EST.*
