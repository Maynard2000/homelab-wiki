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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `rag`, `wiki`, `gpu`, `service`, `node`) force CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Final fallback.** If the LLM call fails or returns an unparseable response, a secondary keyword check applies: strategy triggers → STRATEGY, otherwise → CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It uses a **candidate-matching** approach:

- **`_top_candidates(prompt, context, k=8)`** performs stem-based keyword scoring against the `REGISTRY` (tool registry). It extracts meaningful words (≥ 3 chars, stop-word filtered), stems them to 5 characters, and scores each tool by name-match weight (3×) and description-match weight (2×). Context words from prior turns score at 1×. The top 8 candidates are returned.

- **`evaluate_capability_gate(prompt, prev_assistant, prev_user)`** applies hard-coded fast paths before calling the LLM:
  - **Tool creation flow**: Detects `create_tool` confirmation cues (`"yes"`, `"confirm"`, `"go ahead"`, `"stage it"`) when the previous assistant message offered tool creation.
  - **RAG fast path**: If `rag_search` is in the registry and the prompt contains incident-related keywords (`lesson`, `oom`, `incident`, `root cause`), it immediately returns `ACTION_AVAILABLE` with `rag_search`, `read_file`, and `grep_repo` as matched tools.
  - **Wiki curation fast path**: If `curate_wiki` is registered and wiki-related keywords are detected, it routes accordingly.

- **LLM classification**: For prompts that don't hit a fast path, a structured JSON prompt is sent to the router model. The model must return strict JSON with fields: `intent`, `matched_tools`, `mutating`, and `missing_capability`. The `mutating` flag is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

- **Model discovery**: `_get_router_model()` queries `ROUTER_URL/models` to dynamically resolve the model ID, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed since the last run are re-indexed. Deleted files (present in cache but absent on disk) are removed from the index. A `reset=True` flag forces a full rebuild.

**File filtering**: Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. `inventory.json` and `static/sw.js` are explicitly excluded. All collected text passes through `redact_text()` to strip secrets before indexing.

The index endpoint is `RAG_URL/index`, configured via `config.py`.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list and file set, `history_budget.py` ensures the conversation history sent to the model stays within token limits, preventing context overflow on smaller models.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **file-watch map** that triggers wiki page regeneration when source files change. The Tier-0 architecture page (`architecture/02-rag-and-triage.md`) watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

This means any edit to the core pipeline scripts will flag the wiki page for regeneration via the planner's RAG query: `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible LLM endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki repo |

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags the node's `role_badge` as

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:20 AM EST.*
