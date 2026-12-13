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
3. **Short-prompt heuristic** — ≤4 words with no known host/file targets → CHAT.
4. **LLM fallback** — sends the prompt (truncated to 500 chars) to `ROUTER_URL` with `max_tokens: 6`, `temperature: 0.0`, expecting a single-word answer.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate determines *what the model is allowed to do*. It evaluates the prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No live data needed |
| | `ACTION_AVAILABLE` | Tool exists for this task |
| | `ACTION_MISSING` | No tool can fulfill request |
| `matched_tools` | list of tool names | Candidate tools to invoke |
| `mutating` | bool | True if write/deploy/delete |

The gate uses two strategies:

- **`_top_candidates()`** — a lightweight keyword-stem scorer that matches prompt words against tool names and descriptions from `REGISTRY`, returning the top-k (default 8) candidates.
- **LLM classification** — sends the candidate tool list plus the prompt to the 3B model via `ROUTER_URL`, requesting strict JSON output with intent, matched tools, and mutation flag.

Special-case shortcuts exist for common patterns (e.g., incident/OOM keywords auto-match `rag_search`, `read_file`, `grep_repo`; wiki curation keywords auto-match `curate_wiki`).

### sync_rag.py — Vector Index Builder

Rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path / Method |
|--------|--------------|
| `homelab-iac` repo | `~/homelab-iac` (local rglob) |
| `lab-runner` repo | `~/lab-runner` (local rglob) |
| OtterWiki (`wiki.home`) | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Incremental updates use a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`) — only files whose content digest changed are re-embedded. Deleted files are detected and removed from the index. All text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py — Context Window Management

Referenced in the pipeline and watched by `_wiki_planner.py`, this module manages how much conversation history is carried forward into each model call, ensuring the context window stays within the target model's limits.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Config Variable | Purpose |
|----------|----------------|---------|
| `ROUTER_URL` | `config.py` | 3B model (OpenAI-compat API) |
| `RAG_URL` | `config.py` | Qdrant vector DB |
| `WIKI_HOST` | `config.py` | OtterWiki SSH target |

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for the architecture page:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

When any watched file changes, the wiki planner flags the page for regeneration, keeping documentation in sync with code.

### Tool Registration

`sync_rag.py` registers itself as `TOOL_NAME = "sync_rag"` with a description, making it callable from the runner's tool loop. The capability gate can match it when users request index rebuilds or RAG refreshes.

### Execution Flow Summary

1. `runner.py` receives a user prompt.
2. `router_triage.py` assigns a tier (CHAT/CODE/STRATEGY).
3. `capability_gate.py` evaluates tool availability and mutation intent.
4. `history_budget.py` trims context to fit the target model.
5. The prompt is dispatched to the appropriate model endpoint.
6. If tools are matched, the runner executes them in a loop, feeding results back.
7. `sync_rag.py` runs independently (on-demand or scheduled) to keep the Qdrant index fresh.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on a separate GPU so large models don't compete for memory. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt so the model answers from real data, not just training memory. |
| **Qdrant** | An open-source vector database that stores document embeddings and supports fast similarity search. |
| **Tier-0** | The first processing layer — lightweight routing/triage before any heavy model is invoked. |
| **3B

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:50 PM EST.*
