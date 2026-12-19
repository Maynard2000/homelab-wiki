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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY. Prompts ≥ 601 characters also force STRATEGY.

**Layer 2 — Keyword triggers.** A tuple of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `gpu`, `wiki`, `rag`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`tools.REGISTRY`) to produce a structured JSON verdict:

- **`REASONING`** — Conceptual questions, math, or standalone coding help needing no live cluster data.
- **`ACTION_AVAILABLE`** — Requests to scan, audit, inspect, or read live state where a matching tool exists.
- **`ACTION_MISSING`** — External actions no tool can perform.

It also sets **`mutating: true`** only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: prompt words are stemmed to 5 characters, stop words are removed, and each tool's name + description is scored. Current-prompt matches score 3 (name) or 2 (desc); context-only matches score 1. The top 8 candidates are passed to the LLM gate prompt.

**Fast-path shortcuts** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`. Wiki curation cues auto-match `curate_wiki`. Confirmation cues (`yes`, `confirm`, `go ahead`) detect staged tool creation flows.

The model name is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

`sync_rag.py` builds and incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local rglob |
| lab-runner | `~/lab-runner` | Local rglob |
| OtterWiki | `WIKI_HOST` remote | SSH + rglob |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is **redacted** via `redact_text()` before indexing. Incremental updates use a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json` — only changed or new files are re-indexed. Deleted files are detected by comparing previous hashes against the current set. The `reset=True` flag forces a full rebuild.

Wiki documents are collected by SSH-ing into `WIKI_HOST` and running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files.

### _wiki_planner.py — Wiki Sync Watch Config

The wiki planner defines which source files trigger regeneration of each wiki page. For the architecture page (`architecture/02-rag-and-triage.md`), it watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. Changes to any of these files mark the page for re-sync.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP | OpenAI-compat LLM (3B model) |
| `RAG_URL` | HTTP | Qdrant vector DB API |
| `WIKI_HOST` | SSH | OtterWiki remote repo |

`ROUTER_URL` must expose `/chat/completions` and `/models` endpoints. `RAG_URL` must expose an `/index` endpoint for document upserts.

### File Dependencies

The pipeline imports from `config.py` (which defines `ROUTER_URL`, `RAG_URL`, `WIKI_HOST`) and from `tools/` (which exposes `REGISTRY`). The `_wiki_planner.py` module references `RUNNER_DIR` and `IAC_DIR` path constants to locate source files for wiki generation.

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `router_triage.classify_tier()` assigns CHAT/CODE/STRATEGY.
3. `capability_gate.evaluate_capability_gate()` returns intent + matched tools.
4. `history_budget.py` trims conversation history to fit the context window.
5. If `ACTION_AVAILABLE`, matched tools are invoked; otherwise the prompt is sent to the routed model.
6. `sync_rag` runs independently (manually or on schedule) to keep the Qdrant index current.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — GPU memory; the scarce resource that Tier-0 isolation protects |
| **RAG** | Retrieval-Augmented Generation — fetching relevant docs from a vector store

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:42 PM EST.*
