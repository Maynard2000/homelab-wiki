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

1. **Explicit overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompts ≥601 chars → STRATEGY.
2. **Keyword triggers** — STRATEGY triggers (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) and CODE triggers (`hardware`, `ram`, `status`, `scan`, `check`, `deploy`, `git`, `gpu`, `service`, etc.).
3. **LLM fallback** — sends the prompt (truncated to 500 chars) to `ROUTER_URL/chat/completions` with `max_tokens: 6`, `temperature: 0.0`, expecting a single-word response.

If the LLM call fails or times out (2.5s), a keyword-based fallback returns STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate determines whether the prompt needs **live cluster data** or is purely conceptual. It returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | What kind of task |
| `matched_tools` | list of tool names | Which tools can help |
| `mutating` | `true`/`false` | Will it write/change state? |
| `missing_capability` | string or `null` | Gap description |

**Tool candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring against the `REGISTRY` dictionary — no embeddings needed. It extracts stemmed keywords from the prompt (and optionally prior context), scores each tool's name and description, and returns the top 8 candidates.

The gate then sends these candidates to the 3B model with a strict JSON-output prompt (`GATE_PROMPT`) for final classification.

**Hardcoded fast-paths** bypass the LLM for known patterns:
- Incident/lesson keywords (`oom`, `status=9`, `incident`, `root cause`) → auto-match `rag_search`, `read_file`, `grep_repo`.
- Wiki curation keywords → auto-match `curate_wiki`.
- Tool creation confirmation cues (`yes`, `confirm`, `go ahead`, `stage it`) → detect if the previous assistant message offered `create_tool`.

### sync_rag.py — Vector Index Builder

Rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path | Content |
|--------|------|---------|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | `WIKI_HOST:/opt/otterwiki/app-data/repository` | `.md` files via SSH |

Incremental sync uses a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`). Only files whose content digest changed are re-indexed. Deleted files are detected and removed from the index. Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.

Wiki documents are fetched via SSH (`run_ssh`) to the `WIKI_HOST`, collected as JSON, then redacted before indexing.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Config Key | Protocol |
|---------|-----------|----------|
| Router (3B) | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant (RAG) | `RAG_URL` | HTTP REST |
| Wiki host | `WIKI_HOST` | SSH |

All three are defined in `config.py` and consumed by the respective modules.

### File Watch & Wiki Planner

The `_wiki_planner.py` module declares which source files trigger wiki page regeneration. For this page (`architecture/02-rag-and-triage.md`), the watched files are:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `tools/sync_rag.py`

When any of these change, the wiki planner queues a regeneration using the RAG query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"` to pull fresh context.

### Execution Flow Summary

1. `runner.py` receives the user prompt.
2. `router_triage.py` assigns a tier (CHAT/CODE/STRATEGY).
3. `capability_gate.py` evaluates intent, selects tool candidates, and returns a JSON verdict.
4. `history_budget.py` trims conversation history to fit the target model's context window.
5. The prompt + matched tools + trimmed history are dispatched to the appropriate reasoning model.
6. If `rag_search` is matched, `sync_rag.py`'s Qdrant index is queried for grounded documentation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt so the model answers from real data, not just training memory. |
| **VRAM** | Video RAM — GPU memory. "VRAM isolation" means keeping small models on GPU while offloading or swapping larger ones only when needed. |
| **TF** | Term Frequency — a simple keyword

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:48 PM EST.*
