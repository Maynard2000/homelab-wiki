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
2. **Keyword triggers** — strategy keywords (`architect`, `refactor`, `ansible`, `playbook`, `systemd`) → STRATEGY; tool keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `gpu`) → CODE.
3. **LLM fallback** — sends the prompt (truncated to 500 chars) to `ROUTER_URL` with `max_tokens: 6`, `temperature: 0.0` and parses the single-word response.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate determines *what the model is allowed to do*. It returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | Pure conceptual — no live data needed |
| `intent` | `ACTION_AVAILABLE` | Live lookup needed, tool exists |
| `intent` | `ACTION_MISSING` | Action requested, no tool available |
| `mutating` | `true`/`false` | Will write/edit/deploy/restart? |
| `matched_tools` | list | Relevant tool names from registry |

The gate uses `_top_candidates()` to score the full `REGISTRY` of tools against the prompt using stem-matching (5-char prefixes, stop-word filtered). Top-8 candidates are presented to the 3B model with a strict JSON classification prompt.

**Special fast-paths** bypass the LLM:
- Incident keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`.
- Tool creation flows (`make a tool`, `create a tool`) and confirmation patterns (`yes`, `confirm`, `go ahead`) are detected from previous assistant messages.

### sync_rag.py — Vector Index Builder

Rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Content |
|--------|------|---------|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | `WIKI_HOST` (SSH) | `/opt/otterwiki/app-data/repository` `.md` files |

Incremental sync uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed. Stale entries (files deleted since last sync) are removed from Qdrant. Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.

All document text passes through `redact_text()` before indexing to strip secrets.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Config Key | Role |
|---------|-----------|------|
| Router LLM | `ROUTER_URL` | OpenAI-compat `/chat/completions`, `/models` |
| Qdrant | `RAG_URL` | Vector store `/index` endpoint |
| Wiki host | `WIKI_HOST` | SSH target for OtterWiki repo |

### File Watch & Wiki Planner

The `_wiki_planner.py` module tracks file-change watchers to trigger wiki regeneration. The architecture page (`architecture/02-rag-and-triage.md`) watches:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

When any watched file changes, the planner queues a wiki update with the relevant RAG query context.

### Execution Flow

1. `runner.py` receives the user prompt.
2. `classify_tier()` returns CHAT/CODE/STRATEGY — determines which model endpoint handles the request.
3. `evaluate_capability_gate()` returns intent + matched tools — determines whether the model can act or must reason.
4. `history_budget.py` trims conversation history to fit the target model's context window.
5. If `ACTION_AVAILABLE`, matched tools are invoked (e.g., `rag_search` queries Qdrant, `read_file` reads from disk, `run_ssh` hits remote hosts).
6. If `mutating: true`, the system requires explicit user confirmation before executing.

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing visibility into which tier-0 routing decisions originate from which machine.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store before generating an answer, grounding responses in real data |
| **VRAM** | Video RAM — GPU memory; the scarce resource this architecture isolates by keeping small models on GPU |
| **3B / 14B / 32B** | Parameter count (billions) of a language model; larger = smarter but needs more VRAM |
| **Qdrant** | Open-source vector database used to store document embeddings for similarity search |
| **SHA-256** | Cryptographic hash function; used here to detect file changes without re-reading full

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:29 AM EST.*
