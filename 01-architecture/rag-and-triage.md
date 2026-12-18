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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A curated list of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Tool-oriented keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call times out (2.5 s) or errors, a final keyword check returns STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt needs live cluster data or tool execution. It operates in three stages:

1. **Fast-path heuristics.** Hard-coded cue detection catches tool-creation flows (`"make a tool"`, `"scaffold a tool"`), confirmation patterns (`"yes"`, `"go ahead"`, `"proceed"`), and incident keywords (`"lesson"`, `"oom"`, `"root cause"`) that auto-route to `rag_search`, `read_file`, or `grep_repo`.

2. **Candidate tool scoring.** The `_top_candidates()` function performs stem-based keyword matching against the full `REGISTRY`. It extracts meaningful words (≥ 3 chars, stop-word filtered), stems them to 5 characters, and scores each tool by name-match weight (3×) and description-match weight (2×). Context words from previous turns add 1× weight. The top 8 candidates are returned.

3. **LLM classification.** The candidate list and prompt are sent to the router model with a structured JSON output schema:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "phrase or null"
}
```

- **REASONING** — conceptual questions needing no live data.
- **ACTION_AVAILABLE** — requires live cluster state and a matching tool exists.
- **ACTION_MISSING** — user requests something no tool can perform.
- **mutating** — `true` only on explicit write/save/deploy/delete/commit requests.

The router model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local rglob) |
| `lab-runner` | `~/lab-runner` (local rglob) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is redacted via `redact_text()` before indexing.

**Incremental updates** use a SHA-256 hash cache stored at `~/.cache/raphael_rag_hashes.json`. On each run, only files whose digest changed are re-indexed; stale entries (files deleted since last sync) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

The wiki collection step SSHes into `WIKI_HOST` and runs an inline Python script to collect all `.md` files as JSON, avoiding the need for a local clone.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the triage tier, capability gate result, and budgeted context, then routes to the appropriate model endpoint or executes matched tools.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B triage + gate inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search & index |
| `WIKI_HOST` | SSH | OtterWiki doc retrieval |

`ROUTER_URL` must expose `/models` and `/chat/completions`. `RAG_URL` must expose `/index` for sync operations.

### Wiki Planner Integration

The `_wiki_planner.py` module watches the pipeline files for changes and triggers wiki regeneration. The watched file set includes:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`
- `tools/` directory (for registry changes)

When any watched file changes, the planner regenerates the corresponding wiki page using RAG queries scoped to the relevant source files and configuration.

### Configuration Dependencies

All components import from `config.py`, which must define:

- `ROUTER_URL` — base URL for the lightweight inference endpoint
- `RAG_URL` — base URL for the Qdrant instance
- `WIKI_HOST` — SSH hostname/IP of the OtterWiki server

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:20 AM EST.*
