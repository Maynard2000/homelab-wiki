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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, `service`, etc.) force CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or returns an unparseable response, a final keyword check applies; the fallback default is CODE (or STRATEGY if strategy keywords are present).

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines *what kind of action* is needed:

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — Any request to scan, audit, check, verify, inspect, read, or list live state where a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an external action or hardware control that no registered tool can perform.

The gate also sets a **`mutating`** flag (true only for explicit write, save, edit, restart, deploy, create, delete, or commit requests) and populates `matched_tools` from the registry.

**Candidate selection** uses a lightweight stem-matching algorithm (`_top_candidates`): it extracts meaningful words from the prompt (filtering stop words), stems them to 5 characters, and scores each tool in `REGISTRY` by name/description overlap. The top 8 candidates are passed to the LLM for final intent classification via a structured JSON prompt.

**Hardcoded fast-paths** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`, `proceed`) are detected to handle multi-turn tool staging workflows.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| OtterWiki | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `qdrant_storage` are skipped. Each document is redacted via `redact_text()` before indexing.

**Incremental updates** are achieved through a SHA-256 hash cache stored at `~/.cache/raphael_rag_hashes.json`. On each run, only files whose content hash has changed are re-indexed. Stale entries (files deleted since last sync) are detected and removed from Qdrant. A `reset=True` flag forces a full rebuild.

The Qdrant endpoint is configured via `RAG_URL` in `config.py`, with the index endpoint at `{RAG_URL}/index`.

### history_budget.py — Context Window Management

This module ensures the conversation history sent to the model stays within token limits, trimming older messages as needed. It is watched by `_wiki_planner.py` alongside the core pipeline files.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Config Variable | Protocol |
|---------|----------------|----------|
| Router LLM (3B) | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant Vector DB | `RAG_URL` | HTTP (`/index`) |
| OtterWiki (SSH) | `WIKI_HOST` | SSH (port 22) |

### Wiki Planner Watch List

The `_wiki_planner.py` module tracks these files for automatic wiki regeneration:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `tools/sync_rag.py`
- `tools/` directory (for registry changes)

When any watched file changes, the planner triggers a wiki page update using the relevant source files and RAG queries (e.g., `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`).

### Configuration Dependencies

All components import from `config.py`, which centralizes `ROUTER_URL`, `RAG_URL`, and `WIKI_HOST`. The tool registry (`tools/REGISTRY`) is imported by `capability_gate.py` to enumerate available tools and their descriptions for candidate matching.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector database and injecting them

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:00 PM EST.*
