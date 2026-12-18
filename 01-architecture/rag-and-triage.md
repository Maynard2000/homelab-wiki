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

**Layer 1 — Explicit directives.** User-supplied `@`-tags override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword triggers.** A set of `strat_triggers` (e.g., *architect*, *refactor*, *surgery*, *multi-file*, *ansible*, *playbook*, *systemd*) forces STRATEGY. A set of `tool_triggers` (e.g., *hardware*, *status*, *scan*, *deploy*, *git*, *rag*, *wiki*, *gpu*) forces CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call fails or times out (2.5 s), a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It produces a JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No tools needed |
| `intent` | `ACTION_AVAILABLE` | Tool exists |
| `intent` | `ACTION_MISSING` | No tool available |
| `mutating` | `true`/`false` | Write/deploy flagged |

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scorer: it extracts stemmed words from the prompt and prior context, scores each tool in `REGISTRY` by name/description overlap (weight 3 for name match, 2 for description), and returns the top 8 candidates.

**Hard-coded fast paths** bypass the LLM for known patterns — e.g., prompts mentioning *lesson*, *OOM*, *incident*, or *root cause* immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (*yes*, *confirm*, *proceed*) are detected to handle multi-turn tool staging.

The gate calls `ROUTER_URL/chat/completions` with a structured `GATE_PROMPT` that instructs the 3B model to output strict JSON. The router model name is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is redacted via `redact_text()` before indexing.

**Incremental updates** use SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or that are new) are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from the index. A `reset=True` flag forces a full rebuild.

The index endpoint is `RAG_URL/index`. The RAG node label is resolved from `inventory.json` for human-readable logging.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Role |
|----------|----------|------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B triage + gate inference |
| `RAG_URL` | HTTP (Qdrant REST) | Vector search + indexing |
| `WIKI_HOST` | SSH | OtterWiki repo file retrieval |

All three are defined in `config.py` and consumed by the respective modules.

### File Watch & Wiki Planning

The `_wiki_planner.py` module defines a **watch list** for automated wiki regeneration. The `architecture/02-rag-and-triage.md` page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files trigger a wiki page refresh via the planner's RAG query: *"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"*.

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `classify_tier()` in `router_triage.py` assigns CHAT/CODE/STRATEGY.
3. `evaluate_capability_gate()` in `capability_gate.py` determines intent and matched tools.
4. `history_budget.py` trims conversation history to fit the target model's context window.
5. If `ACTION_AVAILABLE`, matched tools from `REGISTRY` are invoked; if `REASONING`, the prompt is sent to the routed 14B/32B model.
6. `sync_rag.py` runs independently (manually or via scheduler) to keep the Qdrant index current.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory; the scarce resource that motivates running a small 3B model for routing |
| **RAG** | Retrieval-Augmented Generation — pattern where a language model fetches relevant documents from a

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:37 PM EST.*
