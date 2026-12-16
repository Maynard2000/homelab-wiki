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

**Layer 1 — Explicit directives.** User-supplied `@` tags override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A `strat_triggers` tuple (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`) forces STRATEGY. A `tool_triggers` tuple (`hardware`, `ram`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) forces CODE.

**Layer 3 — Short-prompt heuristic.** If the prompt is ≤ 4 words and contains no `known_targets` (hostnames like `ai-master`, `z170n`, `agx-orin`, file extensions like `.py`, `.yml`), it's classified CHAT.

**Layer 4 — LLM fallback.** The prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier word. If the LLM call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`). It uses a two-phase approach:

**Phase 1 — Candidate selection.** `_top_candidates()` performs stem-based keyword matching against tool names and descriptions. It extracts words ≥ 3 chars (excluding stopwords), stems them to 5 characters, and scores matches: 3 points for name hits, 2 for description hits, weighted by current-prompt vs. context-prompt origin. The top 8 candidates are returned.

**Phase 2 — LLM classification.** A structured `GATE_PROMPT` instructs the 3B model to return strict JSON with four fields:

- **`intent`**: `REASONING` (no live data needed), `ACTION_AVAILABLE` (tool exists), or `ACTION_MISSING` (no tool can fulfill).
- **`matched_tools`**: List of registry tool names.
- **`mutating`**: `true` only for explicit write/save/deploy/delete/commit requests.
- **`missing_capability`**: Short phrase describing the gap, or `null`.

**Hardcoded fast-paths** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`. Tool-creation confirmation cues (`yes`, `confirm`, `go ahead`) are detected from `prev_assistant` context.

The router model name is resolved dynamically via `GET /models` and cached in `_ROUTER_MODEL`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local `rglob` scan |
| lab-runner | `~/lab-runner` | Local `rglob` scan |
| OtterWiki | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. All text passes through `redact_text()` before indexing.

**Incremental updates** use SHA-256 hashes (first 16 chars) cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Stale entries (files deleted since last sync) are detected and removed. A `reset=True` flag forces a full rebuild.

The RAG endpoint is configured via `RAG_URL` in `config.py`, with the index endpoint at `{RAG_URL}/index`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search & indexing |
| `WIKI_HOST` | SSH | OtterWiki repo access |

All three are defined in `config.py` and consumed by the respective modules.

### Wiki Planner Integration

`_wiki_planner.py` orchestrates documentation generation. It watches the core pipeline files (`capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`) and triggers regeneration when any change is detected. Each wiki page spec includes a `rag_query` for context retrieval, a list of source `files`, and a `watch` list for change detection.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (context trimming)
  → runner.py (dispatch to model or tool)
  → [optional] rag_search → Qdrant (via RAG_URL)
```

The `sync_rag.py` tool runs independently, typically triggered manually or via the tool loop, to keep the vector index fresh.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:35 PM EST.*
