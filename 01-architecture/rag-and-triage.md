# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

This subsystem is the **Tier-0 intelligence layer** of the lab-runner. Before any prompt reaches a reasoning model, it passes through three sequential gates that decide *what kind of model should handle it*, *which tools it may invoke*, and *how much context history to carry forward*. The design goal is **VRAM isolation**: a small 3B model handles routing and triage cheaply, reserving larger models (14B, 32B+) for tasks that genuinely need deep reasoning.

The pipeline flows as follows:

```
User Prompt
  → router_triage.py   (CHAT / CODE / STRATEGY tier)
  → capability_gate.py (intent + tool matching)
  → history_budget.py  (context window management)
  → runner.py          (dispatch to target model)
```

A parallel **RAG pipeline** (`sync_rag.py` → Qdrant) keeps a vector index of all homelab documentation, wiki pages, and repo files so that tool calls like `rag_search` can retrieve grounded answers without bloating context.

### Key Design Decisions

| Component | Model Used | Purpose |
|-----------|-----------|---------|
| Triage | `qwen2.5-3b-instruct` | Fast tier classification |
| Capability Gate | `qwen2.5-3b-instruct` | Intent + tool matching |
| Reasoning | 14B / 32B+ (routed) | Actual task execution |

The 3B router model is queried via the `ROUTER_URL` endpoint (OpenAI-compatible `/chat/completions` and `/models` API). Both `router_triage.py` and `capability_gate.py` share this endpoint, keeping the routing footprint minimal.

---

## 2. Configuration & Components

### router_triage.py — Tier Classification

Classifies every prompt into exactly one of three tiers:

- **CHAT** — greetings, thanks, simple conversational replies. No tools needed.
- **CODE** — single-file scripts, shell commands, tool lookups, memory/history search, status checks, git/file operations.
- **STRATEGY** — architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis, system planning.

Classification uses a **fast-path heuristic layer** before falling back to the 3B model:

1. **Explicit overrides** — `@router`, `@3b` → CHAT; `@14b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY.
2. **Keyword triggers** — `architect`, `refactor`, `ansible`, `playbook`, `systemd` → STRATEGY; `hardware`, `status`, `scan`, `deploy`, `git` → CODE.
3. **Length heuristic** — prompts ≥ 601 characters auto-escalate to STRATEGY.
4. **Model fallback** — sends a minimal payload (max 6 tokens, temperature 0.0) to `ROUTER_URL/chat/completions` with the 3B model. Timeout is 2.5 seconds.
5. **Default** — falls back to STRATEGY if strategy triggers match, otherwise CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate determines whether the prompt needs live cluster data or tools. It returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | What kind of task |
| `matched_tools` | list of tool names | Which tools to invoke |
| `mutating` | `true`/`false` | Will it write/change state? |
| `missing_capability` | string or `null` | What's unavailable |

**Tool candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring algorithm — no embeddings needed. It extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context words (weight 1), then returns the top 8 tools from `REGISTRY`.

**Fast-path shortcuts** bypass the model entirely for known patterns:
- Incident keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) → auto-match `rag_search`, `read_file`, `grep_repo`.
- Wiki keywords → auto-match `curate_wiki`.
- Tool creation cues (`make a tool`, `create a tool`, `scaffold a tool`) → match `create_tool`.
- Confirmation cues (`yes`, `confirm`, `go ahead`, `do it`) → match when previous assistant offered an action.

The router model name is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Builder

Rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` via SSH | Remote `run_ssh` to `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Stale entries (files deleted since last sync) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

**File filtering**: only `.md`, `.yaml`, `.yml`, `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. All text passes through `redact_text()` before indexing to strip secrets.

The Qdrant endpoint is configured via `RAG_URL` in `config.py`. The index endpoint is `{RAG_URL}/index`.

### history_budget.py — Context Window Management

Referenced in the pipeline and watched by `_wiki_planner.py`, this module manages how much conversation history is carried forward to the reasoning model, ensuring context stays within VRAM and token limits.

---

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` orchestrator watches these files for changes and triggers wiki regeneration:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

When any watched file changes, the planner regenerates the `architecture/02-rag-and-triage.md` wiki page using a RAG query against `capability_gate`, `router_triage`, `history_budget`, `tool loop`, `sync_rag`, `Qdrant`, and `embeddings`.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|-----------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | 3B model endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | OtterWiki SSH target |

### Tool Registry Integration

The capability gate imports `REGISTRY` from `tools/__init__.py`. Each tool entry provides a `name` and `desc` used for candidate scoring. The `sync_rag` tool itself registers as `TOOL_NAME = "sync_rag"` with `TOOL_DESC` describing its rebuild/update behavior.

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags nodes with `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational visibility into which tier-0 components run where.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation"

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:10 PM EST.*
