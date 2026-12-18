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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool-related keywords (`hardware`, `ram`, `status`, `scan`, `check`, `deploy`, `git`, `gpu`, `wiki`, `rag`, `restart`) force CODE. Short prompts (≤ 4 words) with no known host or file targets default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call fails or times out (2.5 s), a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt needs live cluster data or tool execution. It operates in three phases:

**Phase 1 — Fast-path heuristics.** Hard-coded cue detection catches common patterns before any LLM call:
- *Create-tool cues* (`"make a tool"`, `"scaffold a tool"`, `"new tool"`) and *confirmation cues* (`"yes"`, `"confirm"`, `"go ahead"`) are matched against prior assistant messages to detect staged tool creation flows.
- *Incident keywords* (`"lesson"`, `"oom"`, `"status=9"`, `"incident"`, `"root cause"`) auto-route to `rag_search`, `read_file`, and `grep_repo` tools.

**Phase 2 — Candidate tool scoring.** The `_top_candidates()` function performs a lightweight TF-style match against the full `REGISTRY`. It extracts stemmed words (first 5 characters for words ≥ 6 chars) from the prompt and prior context, scores each tool's name and description, and returns the top 8 matches. Name matches score 3×; description matches score 2×; context-only matches score 1×.

**Phase 3 — LLM classification.** The top candidates and prompt are sent to the router model with a structured JSON prompt. The model must return:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "short phrase or null"
}
```

- **REASONING** — No live data needed; pure conceptual or standalone coding help.
- **ACTION_AVAILABLE** — Requires live cluster state AND a matching tool exists.
- **ACTION_MISSING** — User requests something no tool can perform.
- **mutating** — `true` only for explicit write/edit/deploy/delete/commit requests.

The router model name is resolved dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — RAG Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. All text passes through `redact_text()` before indexing.

Incremental updates use a **SHA-256 hash cache** stored at `~/.cache/raphael_rag_hashes.json`. Only files whose digest has changed (or new/deleted files) are re-indexed. A `reset=True` flag forces a full rebuild. Deleted files are detected by comparing previous hashes against the current document set and removed from the index.

Wiki documents are collected by SSH-ing into `WIKI_HOST` and running an inline Python script that walks `/opt/otterwiki/app-data/repository` for `.md` files, returning JSON over stdout.

### Wiki Planner Integration

The `_wiki_planner.py` module maps wiki slugs to their source files and RAG queries. For this page (`architecture/02-rag-and-triage.md`), it watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`, querying RAG for `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | Triage + gate LLM calls |
| `RAG_URL` | HTTP (Qdrant API) | Vector index read/write |
| `WIKI_HOST` | SSH | Remote wiki doc collection |

All LLM calls use `urllib.request` with short timeouts (2–2.5 s) to keep Tier-0 overhead minimal. The router endpoint must expose both `/models` (for model discovery) and `/chat/completions` (for inference).

### File Watch & Sync Triggers

The wiki planner defines `watch` lists per page. When any watched file changes, the corresponding wiki page is flagged for regeneration. The RAG sync (`sync_rag.py`) is invoked as a tool call (`sync_rag`) and can

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:30 AM EST.*
