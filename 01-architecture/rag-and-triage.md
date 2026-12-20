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

**Layer 1 — Explicit directives.** User-supplied model tags override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool keywords (`hardware`, `ram`, `status`, `scan`, `check`, `deploy`, `git`, `gpu`, `wiki`, `rag`, `restart`, etc.) force CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or returns nothing parseable, a final keyword check applies: strategy triggers → STRATEGY, otherwise CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It operates in three stages:

**Stage 1 — Fast-path heuristics.** Hard-coded cue detection catches common patterns before any LLM call:
- *Create-tool cues* (`"make a tool"`, `"scaffold a tool"`, etc.) and *confirmation cues* (`"yes"`, `"confirm"`, `"go ahead"`) are matched against the previous assistant message to detect staged tool creation flows.
- *Incident keywords* (`"lesson"`, `"oom"`, `"incident"`, `"root cause"`) auto-route to `rag_search`, `read_file`, and `grep_repo` tools.

**Stage 2 — Candidate tool selection.** The `_top_candidates()` function performs a lightweight TF-style scoring against the `REGISTRY`. It extracts stemmed keywords (≥ 3 chars, stop-word filtered) from the prompt and prior context, then scores each registered tool by name-match weight (3×) and description-match weight (2×). The top 8 candidates are passed to the LLM.

**Stage 3 — LLM classification.** A structured JSON prompt is sent to the router model. The model must return:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "phrase or null"
}
```

- **REASONING** — Purely conceptual; no live data needed.
- **ACTION_AVAILABLE** — Requires live cluster state AND a matching tool exists.
- **ACTION_MISSING** — User requests something no tool can perform.
- **mutating** — `true` only for explicit write/edit/deploy/delete/commit requests.

The router model name is dynamically fetched from `ROUTER_URL/models` and cached globally, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes (first 16 chars) cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from the index. A `reset=True` flag forces a full rebuild.

**File filtering:** Only `.md`, `.yaml`, `.yml`, and `.py` files are collected. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, and `qdrant_storage` are skipped. All text passes through `redact_text()` before indexing to strip secrets.

The RAG index endpoint is `{RAG_URL}/index`. The `_rag_node_label()` helper resolves the RAG host to a human-readable `hostname (IP)` label using `inventory.json`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | Triage + capability gate LLM calls |
| `RAG_URL` | HTTP | Qdrant vector index CRUD |
| `WIKI_HOST` | SSH | OtterWiki repo file retrieval |

### Wiki Planner Integration

The `_wiki_planner.py` module defines which files to watch for each wiki page. The `architecture/02-rag-and-triage.md` page watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. Changes to any of these trigger a wiki regeneration with the relevant source files and a RAG query (`"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`).

### Telemetry

The `telemetry_payload.py` module tags each node with a `role_badge` — `"CONTROL PLANE"` for the master node, `"WORKER"` otherwise — providing operational context in monitoring output.

### Execution Flow Summary

```
User Prompt
  → router_triage.classify_tier()     → CHAT | CODE | STRATEGY
  → capability_gate.evaluate()        → intent + matched_tools + mutating flag
  → history_budget (context trim)     → token-safe

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:26 PM EST.*
