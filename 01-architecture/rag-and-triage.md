# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the **Tier-0 intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **VRAM isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

The pipeline flows through four sequential components:

1. **`router_triage.py`** — Classifies prompts into three tiers: **CHAT**, **CODE**, or **STRATEGY**.
2. **`capability_gate.py`** — Determines intent, matches candidate tools, and flags mutating operations.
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

This script classifies prompts using a **three-layer decision cascade**:

**Layer 1 — Explicit directives.** User-supplied `@` tags override all heuristics:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword heuristics.** Two trigger lists are checked in order:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others.

Short prompts (≤ 4 words) that contain no known host or file targets are classified as CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. If the LLM call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No live data needed |
| `intent` | `ACTION_AVAILABLE` | Tool match found |
| `intent` | `ACTION_MISSING` | No tool can fulfill |
| `mutating` | `true`/`false` | Write/deploy/delete requested |

**Candidate selection** (`_top_candidates`) uses a stem-matching algorithm: prompt words are stemmed to 5 characters, scored against tool names (weight 3) and descriptions (weight 2), with context words adding weight 1. The top 8 candidates are passed to the LLM for final classification.

**Hard-coded shortcuts** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation flows (`"yes"`, `"confirm"`, `"go ahead"`) are detected via `prev_assistant` text matching.

The gate model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | Wiki host via SSH | Remote `run_ssh` to `WIKI_HOST` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. All text passes through `redact_text()` before indexing.

**Incremental updates** use a SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`). Only files whose digest changed since the last run are re-indexed. Stale entries (files deleted since last sync) are detected and removed. A `reset=True` flag forces a full rebuild.

The RAG endpoint is configured via `RAG_URL` in `config.py`, with the index endpoint at `{RAG_URL}/index`.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines file watchers that trigger wiki regeneration when core pipeline files change. The watched set for the architecture page includes:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

Changes to `tools/` directory trigger a tool registry wiki update.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible LLM endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki repo |

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational context in monitoring output.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (context trimming)
  → runner.py (dispatch to model or tool)
  → sync_rag.py (background index maintenance)
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. VRAM isolation means keeping small models on GPU while larger models load on demand. |
| **RAG** | Retrieval-Augmented Generation — a technique where a model retrieves relevant documents from a vector store before generating an answer, grounding responses in real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **Tier-0** | The

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:25 PM EST.*
