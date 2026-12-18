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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) escalate to STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) route to CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

- **`REASONING`** — Purely conceptual; no live cluster data needed.
- **`ACTION_AVAILABLE`** — A tool in the registry can fulfill the request.
- **`ACTION_MISSING`** — No tool can perform the requested action.
- **`mutating`** — `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: prompt words are stemmed (first 5 chars for words ≥ 6 chars), stop words are removed, and each registry tool's name + description is scored. Current-prompt matches score 2–3× higher than context-only matches. The top 8 candidates are passed to the LLM for final classification.

**Hardcoded fast paths** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`. Tool-creation confirmation flows (`"yes"`, `"confirm"`, `"go ahead"`) are detected via `prev_assistant` context.

The router model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

`sync_rag.py` rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python glob |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is SHA-256 hashed (first 16 hex chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries (deleted files) are removed. All text passes through `redact_text()` before indexing. The Qdrant endpoint is configured via `RAG_URL` in `config.py`.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list alongside the core pipeline files, `history_budget.py` ensures the conversation history sent to the model stays within token limits, preventing context overflow on smaller models.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **file-watch manifest** that triggers wiki regeneration when core pipeline files change. The relevant watch group for this subsystem includes:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

When any watched file changes, the planner re-generates the corresponding wiki page (`architecture/02-rag-and-triage.md`) using the RAG query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"` and pulls context from the listed source files.

### Ports & Endpoints

| Endpoint | Config Key | Protocol |
|----------|-----------|----------|
| Router LLM | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant vector DB | `RAG_URL` | HTTP REST |
| OtterWiki host | `WIKI_HOST` | SSH |

The router endpoint exposes `/models` (model discovery) and `/chat/completions` (inference). The Qdrant index endpoint is at `{RAG_URL}/index`.

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` of `"CONTROL PLANE"` (master) or `"WORKER"`, integrating the routing layer into the broader homelab observability stack.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt so the LLM answers from real data, not just training memory. |
| **Qdrant** | An open-source vector database used to store document embeddings for similarity search. |
| **TF-style scoring** | Term-frequency–style scoring — a simple relevance heuristic that counts how often query terms appear in a document (here,

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:28 PM EST.*
