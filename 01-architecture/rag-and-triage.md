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

**Layer 2 — Keyword triggers.** A `strat_triggers` tuple (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`) forces STRATEGY. A `tool_triggers` tuple (`hardware`, `ram`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) forces CODE. Short prompts (≤ 4 words) with no known target host default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** On timeout or error, a final keyword check returns STRATEGY or defaults to CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON dict:

```json
{"intent": "REASONING"|"ACTION_AVAILABLE"|"ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed words (first 5 chars for words ≥ 6 chars) from the prompt and prior context, then scores each tool's name and description. Current-prompt stems score 3× in the name or 2× in the description; context-only stems score 1×. The top 8 candidates are passed to the LLM.

**Fast-path rules** bypass the LLM for known patterns:
- `rag_search` + incident keywords (`lesson`, `oom`, `incident`, `root cause`) → `ACTION_AVAILABLE` with `rag_search`, `read_file`, `grep_repo`.
- `curate_wiki` + wiki-related keywords → `ACTION_AVAILABLE`.
- Tool-creation cues (`make a tool`, `scaffold a tool`) or confirmation phrases (`yes`, `confirm`, `go ahead`) are handled inline.

**Model discovery** (`_get_router_model`) queries `ROUTER_URL/models` once, caching the first model ID. Falls back to `qwen2.5-3b-instruct` on failure.

### sync_rag.py — Vector Index Builder

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local `rglob` |
| `lab-runner` | `~/lab-runner` | Local `rglob` |
| OtterWiki | `WIKI_HOST` remote | SSH + `rglob` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is **redacted** via `redact_text()` before indexing.

**Incremental updates** use a SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`). Only files whose digest changed are re-indexed. Stale entries (files deleted since last sync) are detected and removed. A `reset=True` flag forces a full rebuild.

The RAG endpoint is configured via `RAG_URL` in `config.py`, and the wiki host via `WIKI_HOST`. The `_rag_node_label()` function resolves the RAG host to a human-readable `hostname (IP)` pair using `inventory.json`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Config Key | Protocol |
|----------|-----------|----------|
| Router LLM | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant RAG | `RAG_URL` | Qdrant REST API |
| Wiki host | `WIKI_HOST` | SSH (port 22) |

The router endpoint must expose `/chat/completions` and `/models`. The Qdrant instance must expose an `/index` endpoint at `RAG_URL/index`.

### File Watch & Wiki Planner

The `_wiki_planner.py` module defines a **file-watch map** for automated wiki regeneration. The `architecture/02-rag-and-triage.md` page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

When any watched file changes, the planner triggers a RAG query (`"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`) and feeds the relevant source files as context for wiki regeneration.

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `classify_tier()` selects CHAT/CODE/STRATEGY.
3. `evaluate_capability_gate()` determines intent and matched tools.
4. `history_budget.py` trims conversation history to fit the model's context window.
5. If `ACTION_AVAILABLE`, matched tools execute (including `rag_search` against Qdrant).
6. If `REASONING`, the prompt is forwarded to the routed model (14B/32B+).
7. `mutating: true` flags trigger a confirmation gate before execution.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The lightweight routing/triage layer that runs

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:29 PM EST.*
