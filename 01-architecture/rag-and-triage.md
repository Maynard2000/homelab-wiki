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
2. **Keyword triggers** — `architect`, `refactor`, `surgery`, `multi-file`, `ansible`, `playbook`, `systemd` → STRATEGY; `hardware`, `ram`, `status`, `scan`, `deploy`, `git`, `gpu`, `wiki`, `rag` → CODE.
3. **Length heuristic** — prompts ≥ 601 characters auto-escalate to STRATEGY.
4. **Model fallback** — sends a minimal payload (`max_tokens: 6`, `temperature: 0.0`) to `ROUTER_URL/chat/completions` with the `qwen2.5-3b-instruct` model. Timeout is 2.5 seconds; on failure, defaults to STRATEGY if strategy triggers match, otherwise CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate determines whether the prompt needs live cluster data or tools. It returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No tools needed; pure conceptual |
| `intent` | `ACTION_AVAILABLE` | Tools match the request |
| `intent` | `ACTION_MISSING` | No tool can fulfill it |
| `mutating` | `bool` | True if write/edit/deploy |

The gate uses a **candidate tool selection** function (`_top_candidates`) that scores tools from the `REGISTRY` against the prompt using stem-matching (5-character prefixes), weighting name matches 3× and description matches 2×. Up to 8 candidates are passed to the 3B model for final classification.

**Hardcoded fast-paths** bypass the model for known patterns:

- Incident keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) → auto-match `rag_search`, `read_file`, `grep_repo`.
- Wiki curation keywords → auto-match `curate_wiki`.
- Tool creation flows (`create a tool`, `build a tool`) with confirmation detection from previous assistant messages.

The router model name is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Builder

Rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` via SSH | Remote `run_ssh` to `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. All text passes through `redact_text()` before indexing to strip secrets.

**Incremental sync** uses a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or new/deleted files) are sent to the Qdrant index endpoint (`RAG_URL/index`). A `reset=True` flag forces a full rebuild.

### history_budget.py — Context Window Management

Referenced in the pipeline and watched by `_wiki_planner.py`, this module manages how much conversation history is carried forward into each prompt, ensuring the context window stays within model limits.

---

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module watches these files for changes and triggers wiki page regeneration:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

The relevant wiki slug is `architecture/02-rag-and-triage.md`, titled **"Tier-0 Capability Gate, Context Budget & RAG Pipeline"**, with the RAG query: *"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"*.

### Key Endpoints & Config Variables

| Variable | Purpose |
|----------|---------|
| `ROUTER_URL` | OpenAI-compatible endpoint for 3B triage/gate model |
| `RAG_URL` | Qdrant vector store base URL |
| `WIKI_HOST` | SSH target for OtterWiki repo access |

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags the master node with role badge `"CONTROL PLANE"` and workers with `"WORKER"`, reflecting the 3-tier asymmetric architecture where the control plane (running Tier-0 routing) is distinct from inference workers.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory so large models aren't crowded out. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt so the model answers from real data instead of guessing. |
| **Qdrant** | An open-source vector database that stores document embeddings and supports similarity search. Used here as the RAG backend. |
| **Tier-0** | The first processing layer. Tier-0 handles routing/triage with a cheap 3B model before any expensive model is invoked. |
| **3B / 14B / 32B

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:10 PM EST.*
