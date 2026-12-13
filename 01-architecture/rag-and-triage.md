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
2. **Keyword triggers** — strategy keywords (`architect`, `refactor`, `ansible`, `playbook`, `systemd`) and tool keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `rag`, `wiki`) short-circuit classification.
3. **Model fallback** — if heuristics are ambiguous, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0` for deterministic single-word output.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines *what the model is allowed to do*. It produces a strict JSON classification:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No live data needed |
| | `ACTION_AVAILABLE` | Tool exists for request |
| | `ACTION_MISSING` | No tool can fulfill it |
| `matched_tools` | tool name list | Which tools to invoke |
| `mutating` | bool | Write/edit/deploy requested |
| `missing_capability` | string/null | Gap description |

The gate uses a **candidate selection** function (`_top_candidates`) that scores all tools in the `REGISTRY` against the prompt using stem-matching (5-char prefixes, stop-word filtered). Current-prompt stems score 3× in tool names and 2× in descriptions; context stems score 1×. The top 8 candidates are presented to the 3B model for final intent classification.

Hard-coded shortcuts bypass the model for known patterns: incident/lesson queries auto-match `rag_search`, `read_file`, `grep_repo`; wiki curation triggers `curate_wiki`.

### history_budget.py — Context Window Management

Manages how much conversation history is carried forward into the reasoning model's context window, preventing token overflow while preserving relevant prior turns.

### sync_rag.py — Vector Index Pipeline

Rebuilds or incrementally updates the **Qdrant** vector database from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python collector |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Incremental updates use a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`) — only files whose content digest changed are re-indexed. Deleted files are detected by comparing previous hashes against the current document set.

All collected text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Config Key | Protocol |
|---------|-----------|----------|
| Router (3B) | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant (RAG) | `RAG_URL` | HTTP REST |
| Wiki host | `WIKI_HOST` | SSH |

The router endpoint exposes `/models` (model discovery) and `/chat/completions` (inference). The capability gate queries `/models` at startup to resolve the active model ID, falling back to `qwen2.5-3b-instruct` if unreachable.

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for automated wiki regeneration. The Tier-0 architecture page (`architecture/02-rag-and-triage.md`) watches:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

When any watched file changes, the wiki planner triggers a regeneration cycle using the RAG query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"` to pull grounded context from the vector store.

### Tool Registry Integration

The capability gate imports `REGISTRY` from `tools/__init__.py`. Each tool entry provides a `name` and `desc` used in candidate scoring. The `sync_rag` tool itself is registered with `TOOL_NAME = "sync_rag"` and can be invoked by the reasoning model to trigger index rebuilds on demand.

### Execution Flow Summary

1. Prompt arrives → `router_triage.py` assigns tier (heuristic or 3B model).
2. Tier + prompt → `capability_gate.py` selects top-8 tool candidates, queries 3B for intent JSON.
3. Intent result → `history_budget.py` trims context to fit target model's window.
4. Final payload → `runner.py` dispatches to the appropriate reasoning model endpoint.
5. If `rag_search` is matched → Qdrant vector lookup provides grounded documentation snippets injected into context.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|-----------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data |
| **VRAM** | Video RAM — GPU memory; the scarce resource this architecture isolates by keeping small models on separate allocations |
| **3B / 14

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:49 PM EST.*
