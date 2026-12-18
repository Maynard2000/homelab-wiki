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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A curated list of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Tool-oriented keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Final fallback.** If the LLM call fails or times out (2.5 s), a secondary keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates every prompt against the **tool registry** (`REGISTRY` from `tools/__init__.py`). It operates in two phases:

**Phase 1 — Candidate selection (`_top_candidates`).** A lightweight TF-style scorer matches prompt words (and prior context words) against tool names and descriptions. Stop words are filtered, stems are truncated to 5 characters, and the top 8 candidates are returned. Name matches score 3×; description matches score 2×.

**Phase 2 — LLM classification.** The prompt plus candidate tool list is sent to the router model with a structured JSON prompt. The model must return:

```json
{
  "intent": "REASONING" | "ACTION_AVAILABLE" | "ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "phrase or null"
}
```

- **REASONING** — conceptual questions needing no live data.
- **ACTION_AVAILABLE** — request matches a registered tool.
- **ACTION_MISSING** — user wants something no tool can do.
- **mutating** — `true` only for write/edit/deploy/delete/commit actions.

**Hard-coded shortcuts** bypass the LLM for known patterns: incident keywords (`lesson`, `oom`, `root cause`) auto-route to `rag_search`, `read_file`, `grep_repo`. Tool-creation flows (`create_tool`, `make a tool`) and confirmation phrases (`yes`, `confirm`, `go ahead`) are detected via cue lists against the previous assistant message.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, `/opt/otterwiki/app-data/repository` |

**Incremental hashing.** Each document's SHA-256 digest (first 16 hex chars) is cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed. Stale entries (files deleted since last sync) are detected and removed from Qdrant.

**Filtering.** Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are excluded. All text passes through `redact_text()` before indexing.

**Wiki collection.** OtterWiki pages are fetched via SSH (`run_ssh`) with a 12-second timeout, collecting all `.md` files from the repository directory.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the top-level dispatcher that orchestrates triage → gate → budget → model call, handling the tool loop when `ACTION_AVAILABLE` is detected.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible API (3B model) |
| `RAG_URL` | Qdrant vector DB (`/index` endpoint) |
| `WIKI_HOST` | OtterWiki node (SSH access) |

All three are defined in `config.py`. The router model is discovered dynamically via `GET {ROUTER_URL}/models`, falling back to `qwen2.5-3b-instruct` if unreachable.

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines file-watch lists for automated wiki regeneration. The `architecture/02-rag-and-triage.md` page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these trigger a wiki page rebuild with fresh RAG context.

### Telemetry

`telemetry_payload.py` tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — ensuring the pipeline's routing decisions are logged with cluster topology context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. VRAM isolation means keeping small models on separate GPU memory from large ones. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:12 PM EST.*
