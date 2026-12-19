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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword triggers.** A set of `strat_triggers` (e.g., *architect*, *refactor*, *ansible*, *playbook*, *systemd*) forces STRATEGY. A set of `tool_triggers` (e.g., *hardware*, *status*, *scan*, *deploy*, *git*, *gpu*) forces CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call fails, a final keyword check returns STRATEGY or defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool invocation. It uses a **structured JSON prompt** (`GATE_PROMPT`) that instructs the 3B model to return:

- **`intent`**: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tool exists), or `ACTION_MISSING` (no tool can fulfill).
- **`matched_tools`**: List of tool names from the registry.
- **`mutating`**: `true` only if the user explicitly asks to write, deploy, restart, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 tools from `REGISTRY`.

**Hard-coded fast paths** bypass the LLM entirely for known patterns — e.g., prompts mentioning *lesson*, *OOM*, *incident*, or *root cause* immediately match `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (*yes*, *confirm*, *go ahead*) are detected to handle multi-turn tool approval flows.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path | Scope |
|--------|------|-------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | Remote via SSH | All `.md` files |

Incremental updates are achieved via a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`). Only files whose content digest has changed are re-indexed. Stale entries (files deleted since last sync) are detected and removed. The `reset` flag forces a full rebuild.

Files are **redacted** via `redact_text()` before indexing to prevent secrets from entering the vector store. Skipped directories include `.git`, `.venv`, `__pycache__`, `node_modules`, and `qdrant_storage`.

### _wiki_planner.py — Wiki Page Generation

The wiki planner defines structured page specs with associated `rag_query` strings, source file lists, and `watch` paths. For this page (`architecture/02-rag-and-triage.md`), it watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py` — triggering regeneration when any of these files change.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search & indexing |
| `WIKI_HOST` | SSH | OtterWiki repo access |

All three are defined in `config.py` and consumed by the respective modules. The router endpoint exposes `/models` (for model discovery) and `/chat/completions` (for inference). The RAG endpoint exposes `/index` for document upserts.

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `router_triage.classify_tier()` assigns CHAT/CODE/STRATEGY.
3. `capability_gate.evaluate_capability_gate()` determines intent and matched tools.
4. `history_budget.py` trims conversation history to fit the target model's context window.
5. If tools are matched, they execute (SSH, file reads, RAG search) and results are fed back.
6. Final response is generated by the routed model (3B, 14B, or 32B+).

### File Watch & Regeneration

The `_wiki_planner.py` watch list ensures documentation stays current. When any watched file is modified, the corresponding wiki page is regenerated with fresh RAG context from the source files listed in the page spec.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory; the constraint driving model size limits |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating an answer |
| **TF** | Term Frequency — keyword weighting technique used in candidate scoring |
| **SHA-256** | Secure Hash Algorithm (256-bit) — used for content-change detection |
| **Qdrant** | Open-source vector database used as the RAG embedding store |
| **Tier-0** |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:00 PM EST.*
