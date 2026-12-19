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

**Layer 1 — Explicit directives.** User-supplied `@` tags force a tier immediately: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A set of `strat_triggers` (e.g., *architect*, *refactor*, *ansible*, *playbook*, *systemd*) forces STRATEGY. A set of `tool_triggers` (e.g., *status*, *scan*, *deploy*, *gpu*, *wiki*) forces CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, and `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call fails or times out (2.5 s), the script re-checks `strat_triggers` and defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It operates in three stages:

1. **Candidate selection (`_top_candidates`)** — A lightweight TF-style scorer matches prompt words (with 5-char stemming) against tool names and descriptions from `REGISTRY`. Stop words are filtered. The top 8 candidates are returned with truncated descriptions (110 chars).

2. **LLM classification (`GATE_PROMPT`)** — The prompt and candidate tools are sent to the router model, which must return strict JSON:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "phrase or null"
}
```

- **REASONING** — Purely conceptual; no live data needed.
- **ACTION_AVAILABLE** — Requires live cluster state *and* a matching tool exists.
- **ACTION_MISSING** — User wants something no tool can do.

- **mutating** is `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

3. **Pre-emptive overrides** — Before calling the LLM, the function checks for hard-coded patterns:
   - If `rag_search` is in the registry and the prompt mentions *lesson*, *oom*, *incident*, or *root cause*, it short-circuits to `ACTION_AVAILABLE` with `["rag_search", "read_file", "grep_repo"]`.
   - If `curate_wiki` is in the registry and wiki-related keywords are detected, a similar override fires.
   - Confirmation cues (*"yes"*, *"confirm"*, *"go ahead"*) are checked against the previous assistant message to detect staged tool creation or mutation approvals.

The router model name is resolved dynamically via `GET {ROUTER_URL}/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is redacted via `redact_text()` before indexing.

**Incremental sync** uses SHA-256 hashes (first 16 hex chars) cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed. Stale entries (files deleted since last sync) are detected and removed. A `reset=True` flag forces a full rebuild.

The index endpoint is `RAG_URL/index`. The RAG node label is resolved from `inventory.json` for display purposes.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | Triage + gate inference |
| `RAG_URL` | HTTP (Qdrant REST) | Vector search + index |
| `WIKI_HOST` | SSH | OtterWiki doc retrieval |

All three are defined in `config.py` and consumed by the respective modules.

### Wiki Planner Integration

`_wiki_planner.py` defines the wiki page structure and watches source files for changes. The Tier-0 architecture page (`architecture/02-rag-and-triage.md`) watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

When any watched file changes, the planner triggers a wiki regeneration with the relevant source files and a RAG query (`"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`) to pull in supporting context.

### Telemetry

`telemetry_payload.py` tags each node with a `role_badge` — **CONTROL PLANE** for the master node, **WORKER** for others — ensuring the routing layer can distinguish control-plane requests from worker-level operations.

### Execution Flow Summary

```
User Prompt
  → router_triage.classify_tier()     # CHAT / CODE / STRATEGY
  → capability_gate.evaluate()        # REASONING / ACTION_AVAILABLE /

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:30 PM EST.*
