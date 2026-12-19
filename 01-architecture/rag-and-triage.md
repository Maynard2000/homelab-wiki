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

**Layer 1 — Explicit directives.** User-supplied `@` tags override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A set of `strat_triggers` (architect, refactor, surgery, multi-file, diagnose, root cause, strategy, design, ansible, playbook, systemd) forces STRATEGY. A set of `tool_triggers` (hardware, ram, status, scan, check, deploy, git, wiki, log, restart, gpu, etc.) forces CODE.

**Layer 3 — LLM fallback.** If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or times out (2.5 s), a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It uses a **structured JSON prompt** (`GATE_PROMPT`) that asks the 3B model to classify intent into:

- **REASONING** — Purely conceptual; no live data needed.
- **ACTION_AVAILABLE** — Requires scanning, auditing, checking live state, and a matching tool exists.
- **ACTION_MISSING** — User commands an action no tool can perform.

The gate also sets a **`mutating`** flag (true only for write, save, edit, restart, deploy, create, delete, or commit operations) to gate destructive actions behind confirmation.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring algorithm: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), scores every tool in `REGISTRY`, and returns the top 8.

**Fast-path shortcuts** bypass the LLM entirely for known patterns — e.g., prompts mentioning "lesson", "oom", "incident", or "root cause" immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues ("yes", "confirm", "go ahead") are detected to handle multi-turn tool staging flows.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is hashed (SHA-256, first 16 chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries (deleted files) are removed. All text passes through `redact_text()` before indexing to strip secrets.

The wiki collection runs remotely via `run_ssh()` against `WIKI_HOST`, executing a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files.

### _wiki_planner.py — Wiki Page Scheduling

The wiki planner defines structured page specs with `slug`, `title`, `rag_query`, `files`, and `watch` lists. For this page (`architecture/02-rag-and-triage.md`), it watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py` — triggering regeneration when any change.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + indexing |
| `WIKI_HOST` | SSH | Remote OtterWiki repo access |

`ROUTER_URL` must expose `/models` (for model discovery) and `/chat/completions` (for triage and gate inference). `RAG_URL` must expose `/index` for document upsert and deletion.

### Configuration (`config.py`)

Key variables consumed by this subsystem:

- **`ROUTER_URL`** — Base URL of the lightweight inference server (e.g., Ollama or llama.cpp).
- **`RAG_URL`** — Base URL of the Qdrant instance.
- **`WIKI_HOST`** — Hostname/IP of the OtterWiki server for remote doc collection.

### Tool Registry Integration

`capability_gate.py` imports `REGISTRY` from `tools/__init__.py`. Each tool entry provides `name` and `desc` fields used by `_top_candidates()` for scoring. The `rag_search` tool must be registered for the fast-path incident/lesson detection to activate.

### File Watch & Regeneration

The `_wiki_planner.py` watch list ensures the wiki page regenerates when core pipeline files change. The `sync_rag.py` hash cache (`~/.cache/raphael_rag_hashes.json`) enables incremental updates — a full reset is available via `reset=True`.

### Telemetry

`telemetry_payload.py` tags nodes with `role_badge` ("CONTROL PLANE" for master, "WORKER" otherwise), which feeds into the broader operational dashboard.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:55 AM EST.*
