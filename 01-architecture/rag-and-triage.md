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

**Layer 2 — Keyword triggers.** A set of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `wiki`, `rag`, etc.) route to CODE.

**Layer 3 — LLM fallback.** If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster interaction:

- **`REASONING`** — Purely conceptual; no tools needed.
- **`ACTION_AVAILABLE`** — Requires live data and a matching tool exists in `REGISTRY`.
- **`ACTION_MISSING`** — User requests an action no tool can perform.

The `_top_candidates()` function performs a lightweight TF-style match: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), scoring every tool in `REGISTRY` and returning the top 8 candidates. These candidates, plus the prompt, are sent to the 3B model with a structured JSON output schema (`intent`, `matched_tools`, `mutating`, `missing_capability`).

**Mutation detection** is explicit: `mutating` is `true` only when the user says *write, save, edit, restart, deploy, create, delete,* or *commit*.

**Fast-path shortcuts** bypass the LLM for known patterns — e.g., incident-related keywords (`lesson`, `oom`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected when the previous assistant message offered a tool action.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is hashed (SHA-256, first 16 chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries (deleted files) are removed from Qdrant. All text passes through `redact_text()` before indexing to strip secrets.

The `RAG_URL` and `WIKI_HOST` are imported from `config.py`. The `_rag_node_label()` helper resolves the RAG host's IP to a human-readable `hostname (IP)` pair using `inventory.json`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + index |
| `WIKI_HOST` | SSH | Remote OtterWiki repo access |

### Wiki Planner Integration

The `_wiki_planner.py` module watches the core pipeline files — `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py` — to trigger wiki regeneration when any of these change. The architecture page (`architecture/02-rag-and-triage.md`) is keyed to the RAG query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"` and pulls context from `inventory.json`, `profile_infra.yaml`, and `config.py`.

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` of `CONTROL PLANE` (master) or `WORKER`, ensuring the routing layer is always identified in monitoring output.

### Execution Flow Summary

1. User prompt arrives at `runner.py`.
2. `router_triage.py` assigns a tier (CHAT/CODE/STRATEGY) via rules → LLM fallback.
3. `capability_gate.py` evaluates intent, selects top-8 tool candidates, and calls the 3B model for structured classification.
4. `history_budget.py` trims conversation history to fit the target model's context window.
5. `runner.py` dispatches to the appropriate model or executes matched tools.
6. `sync_rag.py` runs on schedule or on-demand to keep the Qdrant index current.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU; the reason for model isolation |
| **RAG** | Retrieval-Augmented Generation — fetching relevant docs before answering |
| **TF** | Term Frequency — simple keyword-counting relevance scoring |
| **SHA-256** | Secure Hash Algorithm (256-bit) — used for file-change detection |
| **Qdrant** | Open-source vector database that

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:18 PM EST.*
