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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all heuristics: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword triggers.** A set of `strat_triggers` (e.g., *architect*, *refactor*, *ansible*, *playbook*, *systemd*) forces STRATEGY. A set of `tool_triggers` (e.g., *hardware*, *status*, *scan*, *deploy*, *git*, *gpu*) forces CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no heuristic fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct` at `temperature=0.0` and `max_tokens=6`. The response is parsed for the first matching tier keyword. On timeout or error, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires **live cluster actions** or is purely conceptual. It produces a JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No live data needed |
| `intent` | `ACTION_AVAILABLE` | Tool exists for this task |
| `intent` | `ACTION_MISSING` | No tool can fulfill request |
| `mutating` | `true` / `false` | Write/deploy/delete requested |

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring algorithm: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and prior context (weight 1), then returns the top 8 tools from `REGISTRY`.

**Fast-path overrides** bypass the LLM for known patterns — e.g., prompts mentioning *lesson*, *oom*, *incident*, or *root cause* immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (*yes*, *confirm*, *go ahead*) are detected to handle multi-turn tool staging flows.

The gate model is resolved dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` remote | SSH + Python collector |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is SHA-256 hashed (first 16 chars) and compared against `~/.cache/raphael_rag_hashes.json` — only changed or new files are re-indexed. Deleted files are detected and removed from the index. All text passes through `redact_text()` before indexing to strip secrets.

The wiki collector SSHes into `WIKI_HOST`, runs an inline Python script to walk `/opt/otterwiki/app-data/repository`, and returns JSON of all `.md` files.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Role |
|----------|----------|------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B triage/gate model |
| `RAG_URL` | HTTP (Qdrant API) | Vector store + `/index` |
| `WIKI_HOST` | SSH | OtterWiki repo access |

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch manifest** that triggers wiki regeneration when core pipeline files change. The watched set includes:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

When any of these files are modified, the planner emits a RAG query (e.g., *"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"*) and collects relevant source files for documentation regeneration.

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `classify_tier()` assigns CHAT/CODE/STRATEGY.
3. `evaluate_capability_gate()` determines intent and matched tools.
4. If `ACTION_AVAILABLE`, matched tools execute in a loop; results feed back.
5. If `REASONING`, prompt routes to the assigned reasoning model.
6. `history_budget.py` trims conversation history to fit context limits.
7. `sync_rag.py` runs on schedule or on-demand to keep the Qdrant index fresh.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory; the scarce resource driving model size decisions |
| **RAG** | Retrieval-Augmented Generation — grounding LLM answers in a searchable document index |
| **TF** | Term Frequency — simple keyword-counting relevance scoring |
| **SHA-256** | Secure Hash Algorithm 256-bit — used to detect file changes via content hashing |
| **Tier-0** | The first processing layer; lightweight routing before any heavy model runs |
| **CHAT / CODE / STRATEGY** | Three complexity tiers: casual chat, single-file operations, multi-system planning |
| **REASONING / ACTION_AVAILABLE / ACTION_MISSING** | Capability gate intents: no tools needed, tools exist

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:47 PM EST.*
