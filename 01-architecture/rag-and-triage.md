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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A `strat_triggers` tuple (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`) forces STRATEGY. A `tool_triggers` tuple (`hardware`, `ram`, `status`, `health`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) forces CODE.

**Layer 3 — Short-prompt heuristic.** If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.

**Layer 4 — LLM fallback.** The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. If the LLM call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires **live cluster actions** or is purely conceptual. It uses a structured JSON prompt (`GATE_PROMPT`) that instructs the 3B model to return:

```json
{"intent": "REASONING|ACTION_AVAILABLE|ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

**Intent definitions:**

- **REASONING** — Conceptual questions, math, standalone coding help needing no live data.
- **ACTION_AVAILABLE** — Requests to scan, audit, check, inspect, read, or list live state where a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — External actions no tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The `_top_candidates()` function performs a **stem-based keyword match** against the tool registry. It extracts meaningful words (≥ 3 chars, stop-word filtered), stems them to 5 characters, and scores each tool by name/description overlap. Current-prompt stems score 3× (name) or 2× (description); context stems score 1×. The top 8 candidates are passed to the LLM for final intent classification.

**Hard-coded shortcuts** bypass the LLM for known patterns: prompts containing `lesson`, `oom`, `incident`, or `root cause` immediately trigger `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `proceed`, `stage it`) are detected from `prev_assistant` context to handle multi-turn tool staging flows.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is **redacted** via `redact_text()` before indexing.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or that are new) are re-indexed. Stale entries (files deleted since last sync) are detected and removed from Qdrant. A `reset=True` flag forces a full rebuild.

The wiki collection step uses `run_ssh()` to execute a Python one-liner on the remote OtterWiki host, streaming all `.md` files as JSON. The `RAG_URL` config points to the Qdrant instance; `_rag_node_label()` resolves it to a human-readable hostname from `inventory.json`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible 3B model server |
| `RAG_URL` | Qdrant vector DB (`/index` endpoint) |
| `WIKI_HOST` | OtterWiki node (SSH, port 22) |

### File Watch & Wiki Planner

The `_wiki_planner.py` module defines a **watch list** for automated wiki regeneration. The `architecture/02-rag-and-triage.md` page watches:

`capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

When any watched file changes, the planner triggers a RAG query (`capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings`) and pulls relevant source files as context for wiki page regeneration.

### Integration Flow

1. User prompt enters `runner.py`.
2. `router_triage.py` assigns a tier (CHAT/CODE/STRATEGY).
3. `capability_gate.py` evaluates intent and selects tools from `REGISTRY`.
4. `history_budget.py` trims conversation history to fit the model's context window.
5. If `ACTION_AVAILABLE`, matched tools execute (including `rag_search` against Qdrant).
6. Response is returned to the user.

The `sync_rag` tool is invoked manually or on schedule to keep the vector index fresh. It's registered

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:14 PM EST.*
