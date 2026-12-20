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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `wiki`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no rule fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns a single word: CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call fails, the script re-checks strategy triggers and defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt needs live cluster data or tools. It uses a **structured JSON prompt** (`GATE_PROMPT`) that asks the 3B model to return:

```json
{"intent": "REASONING|ACTION_AVAILABLE|ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

**Intent categories:**

- **REASONING** — Purely conceptual; no live data needed.
- **ACTION_AVAILABLE** — Requires cluster state, file reads, or wiki lookups, and a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User requests an action no tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring algorithm: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and prior context (weight 1), then returns the top 8 tools from `REGISTRY`.

**Hardcoded fast-paths** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| OtterWiki | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. A **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`) enables incremental updates — only changed or new files are re-indexed. Deleted files are detected and removed from the index. All text passes through `redact_text()` before indexing to strip secrets.

### _wiki_planner.py — Wiki Sync Watcher

The wiki planner defines which source files trigger regeneration of specific wiki pages. For example, changes to `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, or `sync_rag.py` trigger a rebuild of the `architecture/02-rag-and-triage.md` page. Each page entry specifies a `rag_query` used to pull relevant context from the vector store during generation.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search & indexing |
| `WIKI_HOST` | SSH | OtterWiki repo access |

`ROUTER_URL` exposes `/models` (model discovery) and `/chat/completions` (inference). `RAG_URL` exposes `/index` for document upsert and delete operations.

### Configuration

All URLs and host references are centralized in `config.py` (`ROUTER_URL`, `RAG_URL`, `WIKI_HOST`). The tool registry is imported from `tools/REGISTRY`, a dictionary mapping tool names to metadata (description, handler).

### Wiki Planner Watch Paths

The `_wiki_planner.py` module defines file-watch lists per wiki page. Key entries for this subsystem:

- **`architecture/02-rag-and-triage.md`** watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`.
- **`tools/03-tool-registry.md`** watches the entire `tools/` directory.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (context trimming)
  → runner.py (dispatch to model or tool)
  → [optional] rag_search → Qdrant (via RAG_URL)
```

The RAG index is updated independently via `sync_rag.py`, which can be triggered manually or on a schedule. It reads from local repos and the remote OtterWiki instance, hashes content, and pushes only deltas to Qdrant.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:00 PM EST.*
