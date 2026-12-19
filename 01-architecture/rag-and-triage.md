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

**Layer 2 — Keyword triggers.** A set of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `wiki`, `rag`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no rule fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster interaction:

- **`REASONING`** — Purely conceptual, math, or standalone coding help needing no live data.
- **`ACTION_AVAILABLE`** — Request to scan, audit, check, or inspect live state *and* a matching tool exists in `REGISTRY`.
- **`ACTION_MISSING`** — User commands an action no tool can perform.

The gate also sets a **`mutating`** flag (true only for explicit write/save/deploy/delete/commit requests) and identifies `missing_capability` when no tool matches.

**Candidate matching** uses `_top_candidates()`, which scores every tool in `REGISTRY` against stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context words (weight 1). The top 8 candidates are passed to the 3B model with a structured JSON prompt for final classification.

**Hardcoded fast-paths** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected when the previous assistant message offered a tool creation or mutation.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Incremental updates use a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`) — only files whose content digest changed are re-indexed. Stale entries (files deleted since last sync) are detected and removed. All text passes through `redact_text()` before indexing to strip secrets.

The index endpoint is `{RAG_URL}/index`, and the RAG node label is resolved from `inventory.json` for display purposes.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Role |
|----------|----------|------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search & indexing |
| `WIKI_HOST` | SSH | OtterWiki repo access |

### Wiki Planner Integration

The `_wiki_planner.py` module watches the core pipeline files (`capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`) and triggers wiki regeneration when any change is detected. The architecture page (`architecture/02-rag-and-triage.md`) is specifically keyed to RAG queries about `capability_gate`, `router_triage`, `history_budget`, `sync_rag`, `Qdrant`, and `embeddings`.

### Configuration Dependencies

All components import from `config.py`, which provides `ROUTER_URL`, `RAG_URL`, and `WIKI_HOST`. The tool registry (`tools/REGISTRY`) is the single source of truth for available capabilities — both the capability gate and the wiki planner reference it. The `inventory.json` file maps hostnames to IPs for node labeling in RAG output.

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` of `CONTROL PLANE` (master) or `WORKER`, ensuring the routing layer can distinguish control-plane nodes from compute workers in telemetry context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU; the reason a small 3B model is used for routing to avoid loading large models into memory unnecessarily. |
| **3B / 14B / 32B** | Parameter count (billions) of a language model. Smaller = faster and less memory; larger = better reasoning. |
| **RAG** | Retrieval-Augmented Generation — a technique where the model retrieves relevant documents from a vector database before answering, grounding responses in real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **Tier-0** | The first processing layer — lightweight routing/triage that runs before any heavy model inference. |
| **REGISTRY** | The Python dictionary of all available tools

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:30 AM EST.*
