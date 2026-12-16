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

**Layer 1 — Explicit directives.** User-supplied `@`-tags override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A curated list of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE.

**Layer 3 — Heuristic length check.** Prompts of ≤ 4 words with no known host or file-extension targets are classified CHAT.

**Layer 4 — LLM fallback.** If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier word. If the LLM call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

- **`REASONING`** — Purely conceptual; no live cluster data needed.
- **`ACTION_AVAILABLE`** — A tool in the registry can fulfill the request.
- **`ACTION_MISSING`** — No tool can perform the requested action.

The function `_top_candidates()` performs a lightweight keyword-stem match (5-char stems, stop-word filtered) against tool names and descriptions, scoring up to **k=8** candidates. These candidates are injected into `GATE_PROMPT`, which asks the 3B model to return strict JSON with `intent`, `matched_tools`, `mutating` (bool), and `missing_capability`.

**Hard-coded fast paths** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected when the previous assistant message offered a tool creation or mutation.

### sync_rag.py — Vector Index Builder

`sync_rag.py` rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local `rglob` |
| lab-runner | `~/lab-runner` | Local `rglob` |
| OtterWiki | `WIKI_HOST` remote | SSH + Python |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. A **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`) enables incremental updates — only changed or new files are re-indexed. Deleted files are detected and removed from the index. All document text passes through `redact_text()` before indexing to strip secrets.

The `RAG_URL` config variable points to the Qdrant instance. The `_rag_node_label()` helper resolves the RAG host to a human-readable `hostname (IP)` pair using `inventory.json`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search & indexing |
| `WIKI_HOST` | SSH | Remote OtterWiki repo access |

### Wiki Planner Watch Files

The `_wiki_planner.py` module defines which files trigger wiki regeneration. The RAG/triage page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files flag the wiki page for re-planning.

### Telemetry

`telemetry_payload.py` tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — providing operational context in telemetry streams.

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `router_triage.py` classifies the tier (CHAT/CODE/STRATEGY).
3. `capability_gate.py` evaluates intent and selects candidate tools.
4. `history_budget.py` trims conversation history to fit the context window.
5. The prompt is dispatched to the appropriate model or tool loop.
6. If `rag_search` is matched, `sync_rag.py`-built Qdrant index provides grounded context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. VRAM isolation means keeping small models on GPU while larger models run separately. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **Tier-0** | The first processing layer — lightweight routing/triage before any heavy model inference. |
| **3B / 14B / 32B** | Model parameter counts (3 billion, 14 billion, 32 billion). Smaller = faster but less capable. |
| **REGISTRY** | The Python dict of all available tools with their names, descriptions, and metadata. |
| **SHA-256** | A cryptographic hash function used

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:50 PM EST.*
