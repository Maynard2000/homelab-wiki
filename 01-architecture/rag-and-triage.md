# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

This subsystem is the **Tier-0 intelligence layer** of lab-runner. Before any prompt reaches a reasoning model, it passes through three sequential gates that decide *what kind of model should handle it*, *which tools it may invoke*, and *how much context history to carry forward*. The design goal is **VRAM isolation**: a small 3B model handles routing and triage cheaply, reserving larger models (14B, 32B+) for tasks that genuinely need deep reasoning.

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

1. **Explicit overrides** — `@router`/`@3b` forces CHAT; `@14b`/`@tactician` forces CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompts ≥601 chars force STRATEGY.
2. **Keyword triggers** — `strat_triggers` (architect, refactor, playbook, systemd…) → STRATEGY; `tool_triggers` (hardware, status, deploy, git…) → CODE.
3. **LLM fallback** — sends the prompt (truncated to 500 chars) to `ROUTER_URL/chat/completions` with `max_tokens: 6`, `temperature: 0.0`. Parses the single-word response.
4. **Default** — falls back to STRATEGY if strat triggers match, otherwise CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate determines *what the model is allowed to do*. It produces a strict JSON object:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name", ...],
  "mutating": true | false,
  "missing_capability": "short phrase or null"
}
```

**Intent categories:**

- **REASONING** — purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — request to scan, audit, inspect live state AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — user commands an action no tool can perform (hardware control, external API).

**Tool candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed words from the prompt (weight 3 if found in tool name, 2 in description) and context (weight 1), then returns the top-k (default 8) tools from `REGISTRY`.

**Mutation detection** — `mutating: true` is set only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit. The gate also detects conversational confirmation flows (e.g., "yes", "go ahead", "stage it") by inspecting `prev_assistant` for phrases like "ready to execute" or "via create_tool if you confirm".

**Hard-coded shortcuts** — certain keyword combos bypass the LLM entirely. For example, if `rag_search` is in the registry and the prompt mentions "lesson", "oom", "incident", or "root cause", the gate immediately returns `ACTION_AVAILABLE` with `[rag_search, read_file, grep_repo]`.

### sync_rag.py — Vector Index Pipeline

Keeps a **Qdrant** vector store current with three document sources:

| Source | Location | Extensions |
|--------|----------|------------|
| homelab-iac | `~/homelab-iac/` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner/` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `WIKI_HOST` via SSH | `.md` |

**Incremental sync logic:**

1. Collects all eligible files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
2. Computes a SHA-256 digest (first 16 hex chars) of each file's redacted text.
3. Compares against `~/.cache/raphael_rag_hashes.json` — only changed or new files are re-indexed.
4. Detects **deleted files** (keys in old cache but not in new scan) and removes them from the index.
5. A `reset=True` flag forces a full rebuild.

Wiki documents are fetched via SSH (`run_ssh`) to `WIKI_HOST`, reading from `/opt/otterwiki/app-data/repository`. All text passes through `redact_text()` before indexing to prevent secrets from entering the vector store.

### history_budget.py — Context Window Management

Referenced in the pipeline and watched by `_wiki_planner.py`, this module manages how much conversation history is carried forward to the reasoning model, ensuring context stays within token limits without losing critical prior turns.

---

## 3. Deployment & Wiring

### Endpoints & Ports

| Component | Endpoint / Config Key | Protocol |
|-----------|----------------------|----------|
| Router (3B) | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant (RAG) | `RAG_URL` | HTTP REST |
| Wiki host | `WIKI_HOST` | SSH |

All URLs are defined in `config.py`. The router endpoint exposes `/models` (for model discovery) and `/chat/completions` (for inference). The RAG endpoint exposes `/index` for document upserts.

### Wiki Planner Watch List

`_wiki_planner.py` defines the architecture page (`architecture/02-rag-and-triage.md`) with these watched files — any change triggers a wiki regeneration:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

The RAG query for this page is: *"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"*.

### Model Discovery

`capability_gate.py` calls `ROUTER_URL/models` at first invocation (cached in `_ROUTER_MODEL` global) to discover the active model ID. Falls back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags the node's `role_badge` as `CONTROL PLANE` for the master node or `WORK

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:43 AM EST.*
