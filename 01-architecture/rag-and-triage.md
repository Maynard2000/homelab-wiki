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

**Layer 2 — Keyword triggers.** A `strat_triggers` tuple (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`) forces STRATEGY. A `tool_triggers` tuple (`hardware`, `ram`, `status`, `scan`, `check`, `deploy`, `git`, `rag`, `wiki`, `restart`, `gpu`, etc.) forces CODE.

**Layer 3 — Short-prompt heuristic.** Prompts ≤ 4 words with no known target hostnames or file extensions default to CHAT.

**Layer 4 — LLM fallback.** If all heuristics miss, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the gate evaluates whether the prompt requires live cluster data or tool execution. It uses a **structured JSON prompt** (`GATE_PROMPT`) that instructs the 3B model to return:

```json
{"intent": "REASONING|ACTION_AVAILABLE|ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

**Intent definitions:**

- **REASONING** — Conceptual questions, math, standalone coding help needing no live data.
- **ACTION_AVAILABLE** — Requests to scan, audit, check, inspect, read, or list live state where a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — External action or hardware control that no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The `_top_candidates()` function performs **stem-based keyword matching** against the tool registry. It extracts meaningful words (≥ 3 chars, stop-word filtered), stems them to 5 characters, and scores each tool's name + description. Current-prompt stems score 3× (name match) or 2× (description match); context stems score 1×. The top 8 candidates are passed to the LLM for final intent classification.

**Hardcoded fast-paths** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`. Confirmation cues (`yes`, `confirm`, `proceed`) detect staged tool creation flows.

### sync_rag.py — Vector Index Pipeline

The [RAG](/glossary#rag) sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local rglob |
| lab-runner | `~/lab-runner` | Local rglob |
| OtterWiki | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. `inventory.json` and `static/sw.js` are explicitly excluded.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Stale entries (files deleted since last sync) are detected and removed. A `reset=True` flag forces a full rebuild.

All document text passes through `redact_text()` before indexing to strip secrets.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible 3B inference |
| `RAG_URL` | Qdrant vector DB |
| `WIKI_HOST` | OtterWiki SSH target |

### Wiki Planner Watch Groups

The `_wiki_planner.py` module defines **watch lists** that trigger wiki regeneration when source files change. The Tier-0 architecture page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

The tool registry page watches the entire `tools/` directory. The 3-tier architecture page watches `inventory.json`, `profile_infra.yaml`, `config.py`, and `README.md`.

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `classify_tier()` selects CHAT/CODE/STRATEGY.
3. `evaluate_capability_gate()` determines intent and matched tools.
4. If `ACTION_AVAILABLE`, matched tools execute via the registry loop.
5. `history_budget.py` trims conversation history to fit context limits.
6. Final prompt + context dispatched to the routed model.

The `sync_rag` tool runs independently (manually or via scheduler) to keep the Qdrant index fresh. It resolves the RAG node label from `inventory.json` for telemetry tagging.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — GPU memory; the scarce resource that Tier-0 isolation protects |
| **RAG** | Retrieval-Augmented Generation — fetching relevant docs from a vector store to ground LLM answers |
| **Qdrant** | Open-source vector database used as the RAG backend |
| **Tier-0** | The lightweight routing

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:05 AM EST.*
