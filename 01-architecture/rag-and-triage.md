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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) escalate to STRATEGY. Tool keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) route to CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On timeout or failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It operates in three stages:

**Stage 1 — Hard-coded fast paths.** Certain patterns bypass the LLM entirely. For example, prompts mentioning `rag_search` alongside incident keywords (`lesson`, `oom`, `incident`, `root cause`) immediately return `ACTION_AVAILABLE` with `rag_search`, `read_file`, and `grep_repo` as matched tools. Confirmation cues (`yes`, `confirm`, `go ahead`) and tool-creation cues (`make a tool`, `scaffold a tool`) are also handled deterministically.

**Stage 2 — Candidate tool scoring.** The `_top_candidates()` function performs a lightweight TF-style match against the `REGISTRY`. It extracts stemmed words (first 5 characters for words ≥ 6 chars) from the prompt and prior context, scores each tool by name-match weight (3×) and description-match weight (2×), and returns the top 8 candidates with truncated descriptions.

**Stage 3 — LLM classification.** The gate prompt asks the 3B model to return strict JSON with four fields:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | Does the prompt need tools? |
| `matched_tools` | list of tool names | Which registry tools apply |
| `mutating` | `true` / `false` | Will state be changed? |
| `missing_capability` | string or `null` | What's unavailable? |

The model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is redacted via `redact_text()` before indexing.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. On each run, only files whose digest changed are re-indexed. Deleted files (present in the old hash cache but absent from the current scan) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

The `RAG_URL` is configured in `config.py` and points to the Qdrant instance. The `_rag_node_label()` helper resolves the RAG host to a human-readable `hostname (IP)` pair using `inventory.json`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Endpoint | Protocol |
|---------|----------|----------|
| Router (3B model) | `ROUTER_URL` (`/chat/completions`, `/models`) | OpenAI-compatible HTTP |
| Qdrant (vector DB) | `RAG_URL` (`/index`) | HTTP |
| OtterWiki | `WIKI_HOST` (SSH) | SSH + Python |

### Wiki Planner Watch Paths

The `_wiki_planner.py` module defines which files trigger regeneration of each wiki page. For the RAG & triage page specifically, it watches:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

When any watched file changes, the planner queues a regeneration using the RAG query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"` to pull relevant context.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (context trimming)
  → runner.py (dispatch to model or tool)
  → [optional] rag_search → Qdrant (via sync_rag.py index)
```

The entire Tier-0 pipeline runs on the control plane node. The 3B model instance serves both triage and capability gate calls, keeping VRAM footprint minimal while the larger models remain available for substantive work.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU.

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:13 PM EST.*
