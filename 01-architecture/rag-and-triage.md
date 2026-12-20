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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Short prompts (≤ 4 words) with no known hostnames or file extensions default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the gate evaluates whether the prompt needs live cluster data or tool execution. It uses a **candidate-matching heuristic** (`_top_candidates`) that scores tools from `REGISTRY` by stem-matching against the prompt and prior context — current-prompt stems score 2–3×, context stems score 1×. The top 8 candidates are passed to the LLM.

The LLM prompt (`GATE_PROMPT`) asks the 3B model to return strict JSON with four fields:

- **`intent`** — `REASONING` (no live data needed), `ACTION_AVAILABLE` (tool exists), or `ACTION_MISSING` (no tool can fulfill).
- **`matched_tools`** — list of tool names from the candidate set.
- **`mutating`** — `true` only for write/edit/deploy/delete/commit operations.
- **`missing_capability`** — short phrase describing the gap, or `null`.

**Hard-coded overrides** bypass the LLM for known patterns: prompts mentioning `lesson`, `oom`, `incident`, or `root cause` auto-route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected when the previous assistant message offered a tool creation or mutation.

The router model name is resolved dynamically from `ROUTER_URL/models` at first call and cached globally, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` via SSH | Remote `run_ssh` to `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. All text is passed through `redact_text()` before indexing to strip secrets.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. On each run, only files whose digest changed are re-indexed. Deleted files are detected by comparing previous hash keys against current ones and removed from the index. A `reset=True` flag forces a full rebuild.

The RAG endpoint is configured via `RAG_URL` in `config.py`, and the wiki host via `WIKI_HOST`. The `_rag_node_label()` helper resolves the RAG host to a human-readable `hostname (IP)` pair from `inventory.json`.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the triage tier, gate intent, and matched tools, then routes the prompt to the appropriate model endpoint or executes tool calls in a loop.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines file-watch mappings that trigger wiki regeneration. The `architecture/02-rag-and-triage.md` page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files flag the wiki page for re-planning, ensuring documentation stays in sync with code.

### Key Endpoints & Config

| Config Key | Purpose |
|------------|---------|
| `ROUTER_URL` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | Qdrant vector DB endpoint |
| `WIKI_HOST` | SSH target for OtterWiki repo access |

### Telemetry

The `telemetry_payload.py` module tags nodes with `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — providing operational context for monitoring dashboards.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The first processing layer — lightweight routing/triage before any heavy model sees the prompt. |
| **VRAM** | Video Random-Access Memory — GPU memory. VRAM isolation means keeping small models on GPU so large models can load separately. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt for grounded answers. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **REGISTRY** | The Python dictionary of all available

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:58 AM EST.*
