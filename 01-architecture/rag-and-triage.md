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

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others

Short prompts (≤ 4 words) without known targets (`ai-master`, `z170n`, `agx-orin`, `pihole`, `sandbox`, `.py`, `.yml`, etc.) default to CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On failure, the system falls back to STRATEGY if strategy triggers are present, otherwise CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/__init__.py`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "description or null"
}
```

**Intent classification rules:**

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Requests to scan, audit, check, verify, inspect, read, or list live state where a matching tool exists in the registry.
- **ACTION_MISSING** — User commands an external action no tool can perform. Conversational statements are never classified as ACTION_MISSING.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate matching** (`_top_candidates`) uses a stem-based scoring algorithm: prompt words (≥ 3 chars, stop words removed) are stemmed to 5 characters and scored against tool names (weight 3) and descriptions (weight 2). Context words from previous turns score weight 1. The top 8 candidates are passed to the LLM for final intent classification.

**Special-case shortcuts** bypass the LLM for known patterns:

- Incident keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`.
- Tool creation flows detect `create_tool` confirmation cues (`yes`, `confirm`, `go ahead`, `proceed`) from previous assistant messages.

The router model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` remote | SSH + Python script |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or new/deleted files) are re-indexed. A `reset=True` flag forces a full rebuild.

**File filtering:**

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Excluded files:** `inventory.json`, `static/sw.js`

All collected text passes through `redact_text()` before indexing to strip secrets. Wiki documents are fetched via `run_ssh()` to `WIKI_HOST`, reading from `/opt/otterwiki/app-data/repository`. The RAG index endpoint is `RAG_URL/index`.

### history_budget.py — Context Window Management

Referenced in the wiki planner watch list alongside `runner.py` and `web.py`, this module manages conversation history to stay within the model's token budget, ensuring the pipeline doesn't overflow context limits during multi-turn interactions.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module watches the following files for changes and triggers wiki regeneration:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

The architecture wiki page (`architecture/02-rag-and-triage.md`) is generated from these source files with the RAG query: *"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"*.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible LLM endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | Remote Ot

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:36 AM EST.*
