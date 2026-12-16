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

**Layer 2 — Keyword triggers.** A `strat_triggers` tuple (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`) forces STRATEGY. A `tool_triggers` tuple (`hardware`, `ram`, `status`, `health`, `scan`, `check`, `deploy`, `git`, `wiki`, `log`, `restart`, `gpu`, etc.) forces CODE.

**Layer 3 — Short-prompt heuristic.** If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.

**Layer 4 — LLM fallback.** The prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. If the LLM call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`). Its LLM prompt (`GATE_PROMPT`) requests strict JSON output with four fields:

- **`intent`** — `REASONING` (no live data needed), `ACTION_AVAILABLE` (tool exists), or `ACTION_MISSING` (no tool can fulfill).
- **`matched_tools`** — List of registry tool names that apply.
- **`mutating`** — `true` only if the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.
- **`missing_capability`** — Short phrase describing what's unavailable, or `null`.

**Candidate selection** uses `_top_candidates()`, a lightweight TF-style scorer. It extracts stemmed words (first 5 chars for words ≥ 6 chars) from the prompt and prior context, scores each registry tool by name/description overlap, and returns the top 8 candidates.

**Hard-coded shortcuts** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-route to `rag_search`, `read_file`, `grep_repo`. Tool-creation confirmation cues (`yes`, `confirm`, `go ahead`, `stage it`) are detected from prior assistant messages.

The router model is discovered dynamically via `GET {ROUTER_URL}/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

`sync_rag.py` rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local `rglob` |
| lab-runner | `~/lab-runner` | Local `rglob` |
| OtterWiki | `WIKI_HOST` via SSH | Remote `run_ssh` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is redacted via `redact_text()` before indexing.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or new/deleted files) are re-indexed. A `reset=True` flag forces a full rebuild. Deleted files are detected by comparing previous vs. current hash keys and removed from the index.

The RAG endpoint is configured via `RAG_URL` in `config.py`, with the index endpoint at `{RAG_URL}/index`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | Triage + gate LLM calls |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + indexing |
| `WIKI_HOST` | SSH | Remote OtterWiki doc fetch |

All three are defined in `config.py` and consumed by the respective modules.

### Wiki Planner Integration

`_wiki_planner.py` defines a declarative page-generation manifest. Each entry specifies a `slug`, `title`, `rag_query`, source `files`, and `watch` list. The architecture page (`architecture/02-rag-and-triage.md`) watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py` — any change triggers a wiki regeneration cycle.

### Telemetry

`telemetry_payload.py` tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational context for monitoring dashboards.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (context trimming)
  → runner.py (dispatch to model/tool)
  → [optional] rag_search → Qdrant (RAG_URL)
```

The RAG pipeline runs independently via `sync_rag.py`, keeping the vector store current so that `rag_search` tool calls always return fresh, grounded results.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. VRAM isolation means keeping small models on separate GPU memory from large ones. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:20 PM EST.*
