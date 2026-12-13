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
- **CODE** — single-file scripts, shell commands, tool lookups, status checks, git/file operations.
- **STRATEGY** — architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis, system planning.

Classification uses a **three-layer cascade**:

1. **Explicit overrides** — `@router`, `@3b` force CHAT; `@14b`, `@tactician` force CODE; `@32b`, `@strategist`, `@think` or prompts ≥601 chars force STRATEGY.
2. **Keyword heuristics** — trigger lists (`strat_triggers`, `tool_triggers`, `known_targets`) catch common patterns without any model call.
3. **LLM fallback** — if heuristics are ambiguous, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0` for deterministic single-word output.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate determines *what the model is allowed to do*. It produces a strict JSON object:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name", ...],
  "mutating": true/false,
  "missing_capability": "short phrase or null"
}
```

**Intent classes:**

| Intent | Meaning |
|--------|---------|
| `REASONING` | Conceptual, math, standalone coding — no live data needed |
| `ACTION_AVAILABLE` | Needs live cluster/file/wiki data AND a matching tool exists |
| `ACTION_MISSING` | User wants an action no registered tool can perform |

The `mutating` flag is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit — this gates destructive operations behind confirmation.

**Tool candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed words from the prompt (weight 3 for name matches, 2 for description matches) and from prior context (weight 1), then returns the top-k (default 8) tools from `REGISTRY`. This avoids expensive embedding lookups at the gate stage.

The gate also includes **hard-coded fast paths** — e.g., if the prompt mentions "lesson", "OOM", "incident", or "root cause", it immediately routes to `rag_search`, `read_file`, and `grep_repo` without an LLM call.

### sync_rag.py — Vector Index Builder

Rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. All text passes through `redact_text()` before indexing to strip secrets.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or that are new) are re-indexed. Stale entries (files deleted from source) are detected and removed from Qdrant. A `reset=True` flag forces a full rebuild.

The RAG endpoint is configured via `RAG_URL` in `config.py`, pointing to the Qdrant instance's `/index` API.

### history_budget.py — Context Window Management

Referenced in the pipeline and watched by `_wiki_planner.py`, this module manages how much conversation history is carried forward into each prompt, ensuring the context window isn't exceeded when dispatching to larger models.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Config Key | Protocol |
|---------|-----------|----------|
| Router (3B) | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant (RAG) | `RAG_URL` | HTTP `/index` |
| Wiki (OtterWiki) | `WIKI_HOST` | SSH |

### File Watch & Wiki Sync

The `_wiki_planner.py` module watches these files for changes and triggers wiki regeneration:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

When any watched file changes, the planner re-runs the RAG query against the updated source to keep documentation in sync with code.

### Tool Registry Integration

`capability_gate.py` imports `REGISTRY` from `tools/__init__.py`. Every tool registered there (with a `name` and `desc`) becomes a candidate for the gate's matching logic. Adding a new tool automatically makes it available for `ACTION_AVAILABLE` classification without modifying the gate itself.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models in cheap memory and only loading large models when needed. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt so the model answers from real data, not just training memory. |
| **Qdrant** | An open-source vector database that stores document embeddings and supports fast similarity search. |
| **TF-style scoring** | Term-Frequency scoring — counting how often words appear to rank relevance, without needing a neural embedding model. |
| **Tier-0** | The first processing layer; the cheapest/fastest model that decides where requests go next. |
| **3B / 14B / 32B** | Parameter counts (billions) of a

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:23 AM EST.*
