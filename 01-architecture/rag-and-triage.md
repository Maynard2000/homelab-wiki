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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword triggers.** A `strat_triggers` tuple catches architecture, refactor, multi-file, Ansible, playbook, and systemd keywords → STRATEGY. A `tool_triggers` tuple catches hardware, status, scan, deploy, git, wiki, and similar operational terms → CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no rule fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for the first matching tier word.

**Layer 4 — Hard fallback.** If the LLM call fails or times out (2.5 s), the script re-checks `strat_triggers` and defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt needs live cluster data or tool execution. It uses a **GATE_PROMPT** sent to the same 3B model, requesting strict JSON output:

```json
{"intent":"REASONING"|"ACTION_AVAILABLE"|"ACTION_MISSING",
 "matched_tools":["name"],"mutating":bool,
 "missing_capability":"short phrase or null"}
```

**Intent categories:**

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live data.
- **ACTION_AVAILABLE** — Request to scan, audit, check, or inspect live state where a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The function `_top_candidates()` performs a lightweight keyword-stem match against the full `REGISTRY` (tool name + description), scoring stems found in names at 3× weight and in descriptions at 2×, returning the top 8 candidates. The gate also includes **hard-coded fast paths** — for example, prompts mentioning "lesson", "oom", or "incident" immediately route to `rag_search`, `read_file`, and `grep_repo` without an LLM call.

### sync_rag.py — Vector Index Builder

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| OtterWiki | SSH to `WIKI_HOST`, repo at `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is SHA-256 hashed (first 16 hex chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries (deleted files) are removed. All text passes through `redact_text()` before indexing to strip secrets.

### _wiki_planner.py — Wiki Page Watcher

The wiki planner defines page slugs with associated `rag_query` strings, source file lists, and `watch` directories. For the Tier-0 architecture page (`architecture/02-rag-and-triage.md`), it watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`, pulling context from those files plus the RAG query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible 3B model server |
| `RAG_URL` | Qdrant vector DB (`/index` endpoint) |
| `WIKI_HOST` | OtterWiki node (SSH for doc collection) |

All three are defined in `config.py`. The router endpoint exposes `/models` (for model discovery) and `/chat/completions` (for triage and gate classification). The Qdrant instance is accessed via `RAG_URL/index` for document upserts.

### File Watch & Reload

The `_wiki_planner.py` configuration maps source files to wiki slugs with `watch` lists. When any watched file changes, the corresponding wiki page is flagged for regeneration. The Tier-0 page watches all six core pipeline scripts, ensuring documentation stays in sync with code.

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `router_triage.py` classifies tier (CHAT/CODE/STRATEGY) via cascade rules + 3B LLM.
3. `capability_gate.py` evaluates intent and selects up to 8 candidate tools from `REGISTRY`.
4. `history_budget.py` trims conversation history to fit the target model's context window.
5. `runner.py` dispatches to the appropriate model endpoint or executes matched tools.
6. `sync_rag.py` runs independently (manually or on schedule) to keep the Qdrant index current.

The entire Tier-0 layer runs on the **control plane** node, identified in telemetry as `CONTROL PLANE` role badge, keeping routing overhead off worker nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:46 PM EST.*
