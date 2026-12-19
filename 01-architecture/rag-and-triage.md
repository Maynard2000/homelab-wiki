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

**Layer 2 — Keyword triggers.** A set of `strat_triggers` (e.g., "architect", "refactor", "ansible", "playbook", "systemd") forces STRATEGY. A set of `tool_triggers` (e.g., "hardware", "status", "scan", "deploy", "git", "gpu") forces CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words.

**Layer 4 — Hard fallback.** If the LLM call fails or times out (2.5 s), the script re-checks `strat_triggers` and defaults to CODE.

### capability_gate.py — Intent & Tool Matching

Once triage selects a tier, the capability gate determines *what kind of action* is needed:

- **`REASONING`** — Purely conceptual; no live cluster data, file scan, or history lookup needed.
- **`ACTION_AVAILABLE`** — The request requires live data *and* a matching tool exists in `REGISTRY`.
- **`ACTION_MISSING`** — The request demands an action no registered tool can perform.

The gate also sets a **`mutating`** flag (`true` only for explicit write/save/deploy/delete/commit requests) and populates `matched_tools` from the registry.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 tools. The gate prompt is sent to the same `ROUTER_URL` model, which returns strict JSON.

**Fast-path shortcuts** bypass the LLM for common patterns — e.g., prompts mentioning "lesson", "OOM", or "root cause" immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues ("yes", "confirm", "go ahead") are detected to handle multi-turn tool staging.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| OtterWiki | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is SHA-256 hashed (first 16 chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries (deleted files) are removed. All text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token limit, ensuring the runner never exceeds VRAM or context constraints. It is watched by `_wiki_planner.py` alongside the other core pipeline files.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible API for 3B triage/gate model |
| `RAG_URL` | Qdrant vector store (`/index` endpoint for sync) |
| `WIKI_HOST` | OtterWiki node (SSH for doc collection) |

All three are defined in `config.py` and consumed by the pipeline scripts.

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for the architecture page:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

When any of these files change, the planner triggers a wiki regeneration for the `architecture/02-rag-and-triage` page, pulling in the relevant source files and running a RAG query against Qdrant for additional context.

### Telemetry

The `telemetry_payload.py` module tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational visibility into which node is handling inference routing.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (trim context)
  → runner.py (dispatch to model or tool)
  → [optional] rag_search → Qdrant (grounded answers)
```

The RAG index is refreshed independently via `sync_rag.py`, which can be triggered manually or on a schedule, ensuring the vector store stays current with repo and wiki changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt so the LLM answers with grounded, factual context. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:50 AM EST.*
