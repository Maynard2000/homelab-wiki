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
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, and others.

Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On failure, the function falls back to STRATEGY if strategy triggers are present, otherwise CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "description or null"
}
```

**Intent classification rules:**

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Request to scan, audit, check, inspect, read, or list live state AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: prompt words are stemmed to 5 characters, stop words are removed, and each tool's name + description is scored. Current-prompt matches score 2–3× higher than context-only matches. The top 8 candidates are passed to the LLM gate prompt.

**Special-case shortcuts** bypass the LLM entirely:

- If `rag_search` is registered and the prompt mentions `lesson`, `oom`, `incident`, or `root cause`, the gate returns `ACTION_AVAILABLE` with `rag_search`, `read_file`, and `grep_repo`.
- If `curate_wiki` is registered and wiki-related keywords are detected, a similar shortcut fires.
- Tool creation flows (`create_tool`, `make a tool`) and confirmation cues (`yes`, `confirm`, `go ahead`) are detected from prior assistant messages.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes (first 16 chars) cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Stale entries (files deleted since last sync) are removed from Qdrant.

**File filtering:** Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are excluded. All text passes through `redact_text()` before indexing.

The `reset` flag forces a full re-index, clearing the hash cache and re-uploading every document.

## 3. Deployment & Wiring

### Wiki Planner Integration

The `_wiki_planner.py` module watches the full pipeline file set for changes and triggers wiki regeneration:

**Watched files:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`.

The planner maps each wiki slug to its source files and a RAG query string. For this page (`architecture/02-rag-and-triage.md`), the RAG query is:

> `capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings`

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `sync_rag.py` | Qdrant server endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki repo |

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags each node with a `role_badge` — **CONTROL PLANE** for the master node, **WORKER** for others — providing operational context for the routing layer.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The first processing layer; lightweight routing/triage before heavy inference

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:22 AM EST.*
