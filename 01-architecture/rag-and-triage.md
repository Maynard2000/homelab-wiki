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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words.

**Layer 4 — Hard fallback.** If the LLM call fails, a final keyword check returns STRATEGY or defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It uses a **structured JSON prompt** (`GATE_PROMPT`) that asks the 3B model to return:

- **`intent`**: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools match), or `ACTION_MISSING` (no tool can fulfill the request).
- **`matched_tools`**: List of tool names from the registry.
- **`mutating`**: `true` only for write/edit/deploy/delete operations.
- **`missing_capability`**: Short phrase describing what's unavailable.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring function — no embeddings required. It extracts stemmed keywords from the prompt and context, scores each tool in `REGISTRY` by name/description overlap, and returns the top 8 candidates.

**Hardcoded fast-paths** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`. Tool-creation confirmations (`yes`, `confirm`, `go ahead`) are detected via `prev_assistant` context.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. A **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`) enables incremental updates — only changed or new files are re-indexed. Deleted files are detected and removed from the index. All text passes through `redact_text()` before indexing to strip secrets.

The `RAG_URL` config value points to the Qdrant instance. The `_rag_node_label()` helper resolves the RAG host to a human-readable `hostname (IP)` label using `inventory.json`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP | OpenAI-compat LLM (3B model) |
| `RAG_URL` | HTTP | Qdrant vector DB |
| `WIKI_HOST` | SSH | OtterWiki remote repo |

### Wiki Planner Integration

`_wiki_planner.py` defines which files to watch for each wiki page. The `architecture/02-rag-and-triage.md` page watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. When any watched file changes, the planner triggers a RAG-assisted wiki regeneration using the configured `rag_query` and source files.

### Tool Registry

Tools are registered in `tools/REGISTRY` (imported by `capability_gate.py`). Each entry provides a `name` and `desc` used by the candidate scoring function. The `sync_rag` tool itself is registered with `TOOL_NAME = "sync_rag"` and can be invoked by the runner when the capability gate matches it.

### Execution Flow Summary

1. User prompt arrives at `runner.py`.
2. `router_triage.py` assigns a tier (CHAT/CODE/STRATEGY).
3. `capability_gate.py` evaluates intent and selects tools.
4. `history_budget.py` trims context to fit the model's window.
5. The prompt is dispatched to the appropriate model or tool loop.
6. If `rag_search` is matched, `sync_rag.py`'s index is queried for grounded context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — GPU memory. "VRAM isolation" means keeping the routing model small so it doesn't compete with larger models for GPU memory. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt so the LLM can give grounded, factual answers. |
| **TF-style scoring** | Term-Frequency scoring — a simple keyword overlap metric (no embeddings) used to rank candidate tools against the prompt. |
| **Qdrant** | An open-source vector database used to store document embeddings for RAG search. |
| **SHA-256** | A cryptographic hash function used here

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:43 PM EST.*
