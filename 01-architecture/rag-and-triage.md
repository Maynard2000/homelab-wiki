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

**Layer 1 — Explicit directives.** User-supplied `@` tags override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword heuristics.** Strategy triggers (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns a single word: CHAT, CODE, or STRATEGY.

**Layer 4 — Final fallback.** If the LLM call fails, a secondary keyword check applies; the default is CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines **what the system should do**:

- **`REASONING`** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **`ACTION_AVAILABLE`** — The request requires live data (cluster state, inventory, files, wiki, memory) **and** a matching tool exists in `REGISTRY`.
- **`ACTION_MISSING`** — The user commands an action no registered tool can perform.

The gate also sets a **`mutating`** flag (true only for explicit write/edit/deploy/delete/commit requests) and identifies `missing_capability` when no tool matches.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 tools from `REGISTRY`.

**Special-case fast paths** exist for common patterns: incident/OOM/root-cause queries auto-match `rag_search`, `read_file`, and `grep_repo`; wiki curation keywords auto-match `curate_wiki`; tool-creation confirmation flows detect `create_tool` staging.

The gate model is resolved dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` remote | SSH + Python collector |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is SHA-256 hashed (first 16 hex chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries are deleted. The `reset` flag forces a full rebuild. All text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py — Context Window Management

This module ensures the conversation history sent to the reasoning model stays within the model's token limit, trimming older messages as needed. It is watched alongside the other pipeline components.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for the architecture page:

- **Watched files:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- **Source files for context:** the same set plus `tools/` directory for the tool registry page
- **RAG query:** `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`

Changes to any watched file trigger a wiki regeneration cycle.

### Key Endpoints & Config

| Config Key | Purpose |
|------------|---------|
| `ROUTER_URL` | OpenAI-compatible endpoint for triage + gate |
| `RAG_URL` | Qdrant server for vector search |
| `WIKI_HOST` | Remote host for OtterWiki repo |

### Telemetry

The telemetry payload tags the node role as `CONTROL PLANE` (master) or `WORKER` based on the `is_master` flag, ensuring routing decisions are logged with infrastructure context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — a technique where the model retrieves relevant documents from a vector store before answering, grounding responses in real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **TF-style scoring** | Term-Frequency scoring — a simple relevance algorithm that counts keyword matches weighted by position (name vs. description). |
| **SHA-256** | A cryptographic hash function used here to detect file changes by comparing content digests. |
| **Tier-0** | The first processing layer — lightweight routing/triage that runs before any expensive model inference. |
| **Mutating** | A flag indicating the user's request will *change* system state (write, deploy, delete) as opposed to read-only queries

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:27 AM EST.*
