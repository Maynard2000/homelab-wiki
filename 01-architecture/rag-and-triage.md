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

**Layer 1 — Explicit directives.** User-supplied `@` tags override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A set of `strat_triggers` (e.g., "architect", "refactor", "ansible", "playbook", "systemd") forces STRATEGY. A set of `tool_triggers` (e.g., "hardware", "status", "scan", "deploy", "git", "gpu") forces CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or returns an unrecognised word, the script falls back to a final keyword check; anything matching strategy triggers returns STRATEGY, otherwise CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate evaluates whether the prompt requires live cluster actions. It operates in three stages:

**Stage 1 — Hard-coded fast paths.** Certain keyword combinations bypass the LLM entirely. For example, if `rag_search` is in the registry and the prompt contains "lesson", "oom", "incident", or "root cause", the gate immediately returns `ACTION_AVAILABLE` with tools `rag_search`, `read_file`, and `grep_repo`. Similarly, `curate_wiki` triggers are checked.

**Stage 2 — Candidate tool scoring.** The `_top_candidates()` function performs a lightweight TF-style match against the `REGISTRY`. It extracts stemmed words (first 5 chars for words ≥ 6 chars), scores each tool by name-match weight (3×) and description-match weight (2×), and returns the top 8 candidates. Context words from previous turns add a secondary score of 1×.

**Stage 3 — LLM classification.** The top candidates and prompt are sent to the router model with a structured JSON prompt. The model must return:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "short phrase or null"
}
```

- **REASONING** — Purely conceptual; no live data needed.
- **ACTION_AVAILABLE** — Requires cluster state, files, or history AND a matching tool exists.
- **ACTION_MISSING** — User commands something no tool can perform.
- **mutating** — `true` only for explicit write/edit/deploy/delete/commit requests.

The gate also detects **confirmation flows**: if the previous assistant message contains phrases like "ready to execute" or "via create_tool if you confirm", and the user replies with "yes", "confirm", or "go ahead", the gate treats it as an approved action.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local `rglob` |
| lab-runner | `~/lab-runner` | Local `rglob` |
| OtterWiki | `WIKI_HOST` remote | SSH + `rglob` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. `inventory.json` and `static/sw.js` are explicitly excluded.

**Incremental sync** uses a SHA-256 hash cache stored at `~/.cache/raphael_rag_hashes.json`. Each document's text is hashed (first 16 hex chars); only documents whose hash changed since the last run are re-indexed. Stale entries (files deleted since last sync) are detected and removed. A `reset=True` flag forces a full rebuild.

All document text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token limit, ensuring the prompt + system message + history stays within bounds. It is watched by `_wiki_planner.py` alongside the other pipeline components.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a wiki page (`architecture/02-rag-and-triage.md`) that watches all pipeline files:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

When any watched file changes, the planner triggers a wiki regeneration for the affected page, keeping documentation in sync with code.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `sync_rag.py` | Qdrant server endpoint |
| `WIKI_HOST` | `sync_rag.py` | Remote host for OtterWiki repo |

The `ROUTER_URL` must expose `/models` and `/chat/completions` endpoints. The capability gate auto-discovers the model ID from `/models` at first call, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

### Telemetry

The `te

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:16 PM EST.*
