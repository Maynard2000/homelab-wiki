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

Prompts ≥ 601 characters are also forced to STRATEGY.

**Layer 2 — Keyword heuristics.** Hard-coded trigger lists short-circuit the LLM call:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`
- **CHAT heuristic:** ≤ 4 words with no known host/file targets → CHAT
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, `list`, and more

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier keywords. On failure, a final keyword re-check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a model tier, the capability gate determines **what the prompt actually needs**:

- **`_get_router_model()`** — Queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct`.
- **`_top_candidates(prompt, context, k=8)`** — Scores every tool in `REGISTRY` against the prompt using stem-matching (5-char prefixes). Current-prompt stems score 3× in tool names, 2× in descriptions; context-only stems score 1×. Returns the top 8 matches.
- **`evaluate_capability_gate()`** — The main entry point. Returns a JSON dict with:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | What the prompt needs |
| `matched_tools` | list of tool names | Candidate tools to invoke |
| `mutating` | `true` / `false` | Write/deploy/delete flagged |
| `missing_capability` | string or `null` | Gap description |

**Special-case shortcuts** fire before the LLM call:

- If `rag_search` is registered and the prompt contains `lesson`, `oom`, `incident`, or `root cause` → auto-matches `rag_search`, `read_file`, `grep_repo`.
- If `curate_wiki` is registered and wiki-related keywords appear → auto-matches wiki tools.
- Tool creation flows (`create_tool`, `make a tool`) and confirmation cues (`yes`, `confirm`, `go ahead`) are detected from `prev_assistant` context.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

**Incremental logic:** SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing old vs. new hash keys and removed from the index. A `reset=True` flag forces a full rebuild.

**Filtering rules:**

- Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`
- Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- Skipped files: `inventory.json`, `static/sw.js`
- All text passes through `redact_text()` before indexing

The index endpoint is `{RAG_URL}/index`. The node label is resolved from `inventory.json` for human-readable logging.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **file-watch manifest** for the architecture page. It monitors these files for changes:

`capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

When any watched file changes, the wiki planner triggers a regeneration of the corresponding documentation page (`architecture/02-rag-and-triage.md`), ensuring docs stay in sync with code.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible LLM endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki repo |

### Telemetry

The `telemetry_payload.py` module tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational context in logs and dashboards.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (context trimming)
  → runner.py (dispatch to model/tool)
  → [optional] rag_search → Qdrant (synced by sync

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:41 PM EST.*
