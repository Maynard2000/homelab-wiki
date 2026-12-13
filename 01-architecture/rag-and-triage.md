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

1. **Explicit overrides** — `@router`/`@3b` forces CHAT; `@14b`/`@tactician` forces CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompts ≥601 chars force STRATEGY.
2. **Keyword triggers** — `strat_triggers` (architect, refactor, ansible, playbook, systemd…) → STRATEGY; `tool_triggers` (hardware, status, scan, deploy, git, gpu…) → CODE.
3. **LLM fallback** — sends the first 500 chars to `ROUTER_URL/chat/completions` with `max_tokens: 6`, `temperature: 0.0`. Parses the single-word response.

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

**Intent classes:**

- **REASONING** — purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — request requires live data (scan, audit, check, inspect) AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — user commands an action no registered tool can perform.

**Tool candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top-8 candidates from `REGISTRY`. These candidates are presented to the 3B model for final intent classification.

**Mutation detection** — `mutating` is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Special-case shortcuts** — hardcoded keyword checks bypass the LLM for common patterns (e.g., "lesson", "oom", "incident" → auto-match `rag_search`, `read_file`, `grep_repo`; "curate_wiki" triggers wiki-specific tools).

### sync_rag.py — Vector Index Builder

Rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python one-liner |

**Incremental logic:** SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or all files on `reset=True`) are re-indexed. Deleted files are detected by comparing previous vs. current hash keys.

**Filtering:** only `.md`, `.yaml`, `.yml`, `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are excluded. All text passes through `redact_text()` before indexing.

### history_budget.py — Context Window Management

Referenced in the pipeline and watched by `_wiki_planner.py`, this module manages how much conversation history is carried forward into each prompt, ensuring the context window stays within model limits.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Config Var | Protocol |
|----------|-----------|----------|
| Router LLM | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant RAG | `RAG_URL` | HTTP REST |
| Wiki host | `WIKI_HOST` | SSH |

The router endpoint exposes `/models` (for model discovery) and `/chat/completions` (for inference). The RAG endpoint exposes `/index` for document upsertion.

### File Watch & Wiki Sync

`_wiki_planner.py` defines a watch list for the architecture page:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

When any of these files change, the wiki planner flags the `architecture/02-rag-and-triage.md` page for regeneration, using the RAG query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"` to pull relevant context.

### Tool Registry Integration

The capability gate imports `REGISTRY` from `tools/__init__.py`. Each tool entry provides a `name` and `desc` used for candidate scoring. The `sync_rag` tool itself is registered with `TOOL_NAME = "sync_rag"` and can be invoked by the model to trigger a full or incremental index rebuild.

### Telemetry

The system reports its role badge as `CONTROL PLANE` for master nodes and `WORKER` for worker nodes, integrated via `telemetry_payload.py`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt so the model answers from real data, not just training memory. |
| **VRAM** | Video RAM — the high-speed memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory so large models aren't competing for space. |
| **3B / 14B / 32

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:29 PM EST.*
