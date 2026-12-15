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

**Layer 2 — Keyword heuristics.** Three trigger lists are checked in order:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Known targets** (hostnames, file extensions): `ai-master`, `z170n`, `agx-orin`, `pihole`, `.py`, `.yml`, `.md`, etc. Short prompts (≤ 4 words) lacking these targets default to CHAT.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc. — route to CODE.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On failure, the system defaults to STRATEGY if strategy triggers are present, otherwise CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and produces a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "description or null"
}
```

**Intent classification rules:**

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Request to scan, audit, inspect, or read live state AND a matching tool exists.
- **ACTION_MISSING** — User commands an action no tool can perform.

**Candidate matching** (`_top_candidates`) uses a lightweight TF-style scoring: prompt words are stemmed to 5 characters, stop words are removed, and each tool's name + description is scored. Current-prompt matches score 2–3× higher than context-only matches. The top 8 candidates are passed to the LLM gate prompt.

**Special-case overrides** fire before the LLM call:

- Prompts containing `lesson`, `oom`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, `grep_repo`.
- `create_tool` confirmation flows are detected via phrase matching (`"yes"`, `"confirm"`, `"stage it"`) against the previous assistant message.

The **mutating** flag is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit — providing a safety gate before destructive operations.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed since the last run are re-indexed. Stale entries (files deleted since last sync) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

**File filtering:** Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are excluded. All text passes through `redact_text()` before indexing.

Wiki documents are collected via SSH to `WIKI_HOST`, running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files and returns JSON.

### Configuration References

| Config Key | Source | Purpose |
|------------|--------|---------|
| `ROUTER_URL` | `config.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `config.py` | Qdrant server base URL |
| `WIKI_HOST` | `config.py` | Remote OtterWiki hostname/IP |

The wiki planner (`_wiki_planner.py`) watches these files for changes and triggers regeneration: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`.

## 3. Deployment & Wiring

### Port & Endpoint Summary

| Endpoint | Protocol | Role |
|----------|----------|------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B triage + gate inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + index writes |
| `WIKI_HOST` | SSH | Remote wiki doc collection |

### Runtime Flow

1. User prompt arrives at `runner.py`.
2. `router_triage.py` classifies tier (CHAT/CODE/STRATEGY) — heuristics first, LLM fallback.
3. `capability_gate.py` evaluates intent against tool registry, returns matched tools + mutating flag.
4. `history_budget.py` trims conversation history to fit the target model's context window.
5. `runner.py` dispatches to the selected model or executes matched tools.
6. `

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:35 AM EST.*
