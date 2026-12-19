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

**Layer 1 — Explicit directives.** User-supplied `@` tags override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `rag`, `wiki`, `restart`, `gpu`, etc.) force CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or returns an unrecognised word, the script falls back to keyword matching and defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines **what the system should do**:

- **`REASONING`** — Purely conceptual or standalone coding help needing no live cluster data.
- **`ACTION_AVAILABLE`** — The request requires live data (scan, audit, check, inspect) and a matching tool exists in `REGISTRY`.
- **`ACTION_MISSING`** — The user commands an action no registered tool can perform.

The gate also sets a **`mutating`** flag (true only for explicit write/save/edit/restart/deploy/create/delete/commit requests) and identifies `missing_capability` when no tool matches.

**Candidate selection** uses a lightweight TF-style scorer (`_top_candidates`). It tokenises the prompt and prior context, strips stop words, stems words to 5 characters, then scores each tool in `REGISTRY` by matching stems against tool name and description. The top 8 candidates are passed to the LLM for final intent classification via a structured JSON prompt.

**Special-case shortcuts** bypass the LLM entirely: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`, `do it`) are detected from prior assistant messages to handle multi-turn tool staging flows.

### sync_rag.py — RAG Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is SHA-256 hashed (first 16 chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries are detected and deleted. All text passes through `redact_text()` before indexing to strip secrets.

The index endpoint is `{RAG_URL}/index`. The `WIKI_HOST` variable points to the OtterWiki server, and documents are collected from `/opt/otterwiki/app-data/repository`.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the tier, intent, and matched tools, then routes the prompt to the appropriate model endpoint or executes tool calls in a loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + indexing |
| `WIKI_HOST` | SSH | Remote OtterWiki doc fetch |

### Wiki Planner Integration

The `_wiki_planner.py` module watches the core pipeline files (`capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`) and triggers wiki page regeneration when any change is detected. The architecture page (`architecture/02-rag-and-triage.md`) is specifically keyed to RAG queries about `capability_gate`, `router_triage`, `history_budget`, `sync_rag`, and `Qdrant embeddings`.

### Configuration Dependencies

All components import from `config.py`, which provides `ROUTER_URL`, `RAG_URL`, and `WIKI_HOST`. The tool registry (`tools/REGISTRY`) is imported by `capability_gate.py` to enumerate available tools. The `inventory.json` file maps hostnames to IPs for RAG node labelling.

### Telemetry

The `telemetry_payload.py` module tags nodes with role badges — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational context that feeds into the triage and capability gate decision-making.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The first processing layer; lightweight routing/triage before heavy inference |
| **VRAM** | Video RAM — GPU memory; "VRAM isolation" means keeping small models on separate GPU memory from large ones |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:26 PM EST.*
