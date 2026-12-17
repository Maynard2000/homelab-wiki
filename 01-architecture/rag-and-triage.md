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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also force STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) escalate to STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) map to CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words.

**Layer 4 — Default.** If the LLM call fails or returns nothing parseable, the script falls back to keyword matching; if still ambiguous, it defaults to **CODE**.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It operates in three stages:

1. **Candidate selection (`_top_candidates`).** A lightweight TF-style scorer tokenizes the prompt and context, strips stop words, and scores every tool in `REGISTRY` by stem-matching against tool names and descriptions. The top 8 candidates are passed to the LLM.

2. **LLM classification (`GATE_PROMPT`).** The 3B model receives the candidate tool list and returns strict JSON with four fields:
   - `intent` — `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools match), or `ACTION_MISSING` (no tool can fulfill the request).
   - `matched_tools` — list of tool names from the candidate set.
   - `mutating` — `true` only if the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.
   - `missing_capability` — short phrase describing the gap, or `null`.

3. **Hard-coded fast paths.** Before invoking the LLM, the gate checks for known patterns: incident-related keywords (`lesson`, `oom`, `root cause`) auto-route to `rag_search`, `read_file`, and `grep_repo`. Tool-creation confirmation cues (`yes`, `confirm`, `go ahead`) are detected from `prev_assistant` context.

The router model name is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is redacted via `redact_text()` before indexing.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed since the last run are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from the index. A `reset=True` flag forces a full rebuild.

The Qdrant endpoint is configured via `RAG_URL` in `config.py`, with the index endpoint at `{RAG_URL}/index`.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list alongside `runner.py` and `web.py`, this module ensures the conversation history sent to the model stays within token limits, trimming older messages as needed.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a watch configuration for the `architecture/02-rag-and-triage.md` wiki page. It monitors these files for changes:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

When any watched file changes, the wiki planner triggers a regeneration of the corresponding documentation page, using `rag_query` terms like `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"` to pull relevant context.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki repo |

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` of `"CONTROL PLANE"` (master) or `"WORKER"`, integrating with the inventory system to distinguish routing infrastructure from compute nodes.

### Tool Registry Integration

The capability gate imports `REGISTRY` from `tools/__init__.py`. Each tool entry provides a `desc` field used by `_top_candidates` for stem-matching. The `rag_search` tool must be present in the registry for incident-related fast paths to activate.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The first processing layer; lightweight routing/tr

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:15 PM EST.*
