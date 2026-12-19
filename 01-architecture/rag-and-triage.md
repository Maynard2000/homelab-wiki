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

**Layer 2 — Keyword triggers.** A set of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) route to CODE.

**Layer 3 — LLM fallback.** If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns a single word: CHAT, CODE, or STRATEGY.

**Layer 4 — Final fallback.** If the LLM call fails, a secondary keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, `capability_gate.py` evaluates whether the prompt requires live cluster data or tool execution. It uses a **structured JSON prompt** (`GATE_PROMPT`) that asks the 3B model to classify intent into:

- **REASONING** — Purely conceptual; no live data needed.
- **ACTION_AVAILABLE** — Requires live data and a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User requests something no tool can perform.

It also sets a **`mutating`** flag (true only for explicit write/edit/deploy/delete/commit requests).

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring algorithm: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 tools from `REGISTRY`. This avoids expensive embedding lookups at the gate stage.

**Hardcoded fast paths** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately trigger `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected to handle multi-turn tool staging flows.

The router model name is resolved dynamically via `GET /models` and cached in `_ROUTER_MODEL`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is hashed (SHA-256, first 16 chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries are detected and deleted. All text passes through `redact_text()` before indexing to strip secrets.

The index endpoint is `RAG_URL/index`, configured via `config.py`.

### history_budget.py & runner.py

`history_budget.py` manages conversation context to stay within model token limits. `runner.py` is the final dispatcher that selects the appropriate model endpoint based on the tier and intent determined upstream.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Endpoint | Protocol |
|---------|----------|----------|
| Router (3B) | `ROUTER_URL` (`/chat/completions`, `/models`) | OpenAI-compat HTTP |
| Qdrant RAG | `RAG_URL` (`/index`) | HTTP |
| OtterWiki | `WIKI_HOST` (SSH) | SSH + Python |

All URLs are defined in `config.py` and resolved at import time.

### Wiki Planner Integration

The `_wiki_planner.py` module watches the core pipeline files (`capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`) and triggers wiki regeneration when any change is detected. It maps each wiki page to a RAG query and a set of source files, ensuring documentation stays in sync with code.

### Telemetry

`telemetry_payload.py` reports node role as `CONTROL PLANE` (master) or `WORKER`, providing operational visibility into the 3-tier architecture.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (context trimming)
  → runner.py (model dispatch)
  → [optional] tool execution via REGISTRY
  → sync_rag.py keeps Qdrant index fresh
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt so the LLM answers from real data. |
| **TF-style scoring** | Term-Frequency scoring — counting keyword matches to rank tools without embeddings. |
| **Open

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:10 AM EST.*
