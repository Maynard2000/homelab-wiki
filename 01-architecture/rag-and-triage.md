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

**Layer 2 — Keyword triggers.** A curated list of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or returns nothing parseable, a final keyword check defaults to STRATEGY or CODE.

Short prompts (≤ 4 words) with no known target host or file extension are classified as CHAT.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines **what the prompt actually needs**:

- **`REASONING`** — Purely conceptual, math, or standalone coding help. No live cluster data, repo scan, wiki, or memory lookup needed.
- **`ACTION_AVAILABLE`** — The request requires live data (scan, audit, check, inspect, read, list) **and** a matching tool exists in `REGISTRY`.
- **`ACTION_MISSING`** — The user commands an external action no tool can perform.

The gate also sets a **`mutating`** flag (`true` only for explicit write/save/edit/restart/deploy/create/delete/commit requests) and populates `matched_tools` and `missing_capability`.

**Candidate selection** uses a lightweight TF-style scorer (`_top_candidates`): it extracts stemmed words from the prompt and prior context, scores each tool in `REGISTRY` by name/description overlap, and returns the top 8 candidates. These are injected into the gate prompt so the 3B model can match intent against available tools.

**Hardcoded fast-paths** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately return `ACTION_AVAILABLE` with `rag_search`, `read_file`, and `grep_repo`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is **redacted** (via `redact_text`) before indexing.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose content changed since the last run are re-indexed. Stale entries (files deleted or renamed) are detected and removed. A `reset=True` flag forces a full rebuild.

The index endpoint is `RAG_URL/index`. The `_rag_node_label()` helper resolves the RAG host's IP to a human-readable `hostname (IP)` label using `inventory.json`.

### history_budget.py — Context Window Management

This module ensures the conversation history sent to the model stays within token limits, trimming older messages as needed. It is watched by `_wiki_planner.py` alongside the other core pipeline files.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | Triage + gate inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + indexing |
| `WIKI_HOST` | SSH | OtterWiki repo access |

`ROUTER_URL` exposes `/models` (model discovery) and `/chat/completions` (inference). `RAG_URL` exposes `/index` for document upserts.

### Wiki Planner Watch List

`_wiki_planner.py` monitors these files for changes and triggers RAG re-indexing or wiki regeneration:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`
- `tools/` directory (for tool registry changes)

### Telemetry

`telemetry_payload.py` tags each node with a `role_badge` — **CONTROL PLANE** for the master node, **WORKER** for others — providing operational context in logs and dashboards.

### Configuration Dependencies

All components import from `config.py`, which supplies `ROUTER_URL`, `RAG_URL`, and `WIKI_HOST`. The tool registry (`tools/REGISTRY`) is imported by `capability_gate.py` to enumerate available tools and their descriptions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt so the model answers with grounded, factual context. |
| **Qdrant** | An open-source vector database

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:29 AM EST.*
