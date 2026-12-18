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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also force STRATEGY.

**Layer 2 — Keyword triggers.** A curated list of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns a single word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or times out (2.5 s), a final keyword check applies; the fallback default is CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines *what kind of action* is needed:

- **REASONING** — Purely conceptual questions needing no live cluster data.
- **ACTION_AVAILABLE** — The request requires inspecting live state *and* a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — The user commands an action no registered tool can perform.

The gate also sets a **`mutating`** flag (true only for explicit write/edit/deploy/delete/commit requests) and identifies a `missing_capability` phrase when no tool matches.

**Candidate selection** uses a lightweight TF-style scorer (`_top_candidates`): it extracts stemmed keywords from the prompt and prior context, scores each tool's name and description against those stems (weight 3 for name matches, 2 for description), and returns the top 8 candidates. These are injected into a structured JSON prompt sent to the same 3B router model, which returns a strict JSON classification.

**Hard-coded fast paths** bypass the LLM entirely for certain patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected to handle multi-turn tool staging flows.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is redacted via `redact_text()` before indexing.

**Incremental updates** use a SHA-256 hash cache stored at `~/.cache/raphael_rag_hashes.json`. On each run, only files whose digest has changed are re-indexed. Deleted files (present in the old cache but absent from the current scan) are removed from the index. A `reset=True` flag forces a full rebuild.

The index endpoint is derived from `RAG_URL` (configured in `config.py`) as `{RAG_URL}/index`.

### history_budget.py — Context Window Management

This module ensures the conversation history sent to the reasoning model stays within the model's token limit. It is watched by `_wiki_planner.py` alongside the other core pipeline files, indicating it is a first-class component of the runner's file-watching and auto-regeneration system.

## 3. Deployment & Wiring

### File Watch & Wiki Planner Integration

The `_wiki_planner.py` module defines a watch list for the Tier-0 architecture page (`architecture/02-rag-and-triage.md`). The watched files are:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

Any change to these files triggers a wiki page regeneration, keeping documentation in sync with code.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki repo |

The `ROUTER_URL` must expose `/models` and `/chat/completions`. The capability gate queries `/models` at startup to discover the active model ID, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

### Tool Registry

`capability_gate.py` imports `REGISTRY` from `tools/__init__.py`. This registry maps tool names to metadata (description, handler). The `_top_candidates` function iterates this registry to find matching tools. The `rag_search` tool, when present in the registry, is auto-matched for incident/lesson queries without an LLM call.

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags nodes with a `role_badge` of `CONTROL PLANE` (master) or `WORKER`, aligning with the 3-tier asymmetric inference architecture where the control plane handles routing and the workers handle heavy reasoning.

## Learning Corner:

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:52 PM EST.*
