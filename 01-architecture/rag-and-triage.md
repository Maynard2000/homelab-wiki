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

**Layer 2 — Keyword heuristics.** Two trigger lists drive fast-path classification without any model call:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `node`, `gpu`, `list`, and others.

Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate performs two jobs:

1. **Candidate tool selection** (`_top_candidates`). A lightweight TF-style scorer matches prompt words (and prior context words) against the `REGISTRY` tool table. Stop words are filtered, stems are truncated to 5 characters, and the top 8 candidates are returned with descriptions.

2. **Intent classification** (`evaluate_capability_gate`). A structured JSON prompt is sent to the same 3B router model. The model returns one of three intents:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Conceptual question, no live data needed |
| `ACTION_AVAILABLE` | Needs cluster/file/wiki data; tool exists |
| `ACTION_MISSING` | User wants something no tool can do |

The gate also sets a **`mutating`** flag — `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit. This flag gates downstream confirmation prompts.

**Special-case overrides** run before the LLM call. For example, prompts containing `lesson`, `oom`, `incident`, or `root cause` are hard-routed to `rag_search`, `read_file`, and `grep_repo` tools. Confirmation cues (`yes`, `confirm`, `proceed`, `do it`) are detected from `prev_assistant` text to handle multi-turn tool staging flows.

The router model name is resolved dynamically at first call via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. All text passes through `redact_text()` before indexing to strip secrets.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or new/deleted files) are sent to the Qdrant `/index` endpoint. A `reset=True` flag forces a full rebuild. Deleted files are detected by comparing previous hash keys against the current set.

### history_budget.py & runner.py

`history_budget.py` manages the conversation context window, trimming older messages to stay within the model's token limit. `runner.py` is the final dispatcher — it receives the triage tier, capability gate result, and budgeted context, then routes the request to the appropriate model endpoint or tool execution loop.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for the architecture page:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

When any watched file changes, the wiki planner triggers a regeneration of the `architecture/02-rag-and-triage.md` page, pulling in the latest source files and running a RAG query against `capability_gate`, `router_triage`, `history_budget`, `sync_rag`, `Qdrant`, and `embeddings`.

### Key Configuration Values

| Config Key | Source | Purpose |
|------------|--------|---------|
| `ROUTER_URL` | `config.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `config.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `config.py` | SSH target for OtterWiki repo |

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool candidates)
  → history_budget.py (context trimming)
  → runner.py (dispatch to model or tool)
  → [optional] rag_search → Qdrant (synced by sync_rag.py)
```

The 3B router model is the **only model loaded for Tier-0 decisions**, keeping VRAM free for larger reasoning models. All routing calls

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:46 AM EST.*
