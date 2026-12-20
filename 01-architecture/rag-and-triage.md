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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword triggers.** A `strat_triggers` tuple (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`) forces STRATEGY. A `tool_triggers` tuple (`hardware`, `ram`, `status`, `scan`, `check`, `deploy`, `git`, `rag`, `wiki`, `restart`, `gpu`, etc.) forces CODE. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call fails or returns an unrecognised word, the script re-checks `strat_triggers` and defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the gate evaluates whether the prompt needs live cluster data or tool execution.

**Candidate selection (`_top_candidates`).** A lightweight TF-style scorer extracts stemmed words (≥ 3 chars, stop-word filtered) from the prompt and prior context, then scores every tool in `REGISTRY` by name and description overlap. The top 8 candidates are passed to the LLM.

**LLM classification.** A structured JSON prompt asks `qwen2.5-3b-instruct` to return:

```json
{"intent": "REASONING|ACTION_AVAILABLE|ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

- **REASONING** — conceptual, math, or standalone coding with no live data needed.
- **ACTION_AVAILABLE** — request to scan, audit, check, inspect, read, or list live state *and* a matching tool exists.
- **ACTION_MISSING** — user commands an action no registered tool can perform.
- **mutating** — `true` only if the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Fast-path overrides.** Before hitting the LLM, the gate checks for hard-coded cues: `rag_search` is auto-matched for incident/lesson/OOM keywords; `curate_wiki` is auto-matched for wiki-related requests; `create_tool` is triggered by explicit tool-building phrases or confirmation follow-ups.

### sync_rag.py — Vector Index Pipeline

The [RAG](/glossary#rag) sync tool rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is SHA-256 hashed; only changed or new files are re-indexed (incremental mode). A `--reset` flag forces a full rebuild. Stale entries (files deleted since last sync) are detected and removed. All text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit the model's context window. `runner.py` is the final dispatcher — it receives the triage tier, gate intent, and matched tools, then routes the prompt to the appropriate model endpoint or executes tool calls in a loop.

## 3. Deployment & Wiring

### Watched Files & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for automated wiki regeneration. The `architecture/02-rag-and-triage.md` page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

When any watched file changes, the planner triggers a wiki page rebuild with fresh source content and a RAG query (`"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`).

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `sync_rag.py` | Qdrant server base URL |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki repo |

### Model Resolution

`capability_gate.py` resolves the router model at runtime by calling `ROUTER_URL/models` and reading the first model ID. If the call fails, it falls back to the hard-coded default `qwen2.5-3b-instruct`. This means the gate adapts automatically if the served model changes, without code edits.

### RAG Index Cache

The hash cache lives at `~/.cache/raphael_rag_hashes.json`. It maps `source:path` keys to 16-character SHA-256 digests. On each sync run, the cache is compared against current file hashes to determine which documents need re-embedding. The `sync_rag` tool resolves its target node label by cross-referencing `RAG_URL` against `inventory.json` for human-readable

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:45 PM EST.*
