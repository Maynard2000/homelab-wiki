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

Classification uses a **three-layer cascade**:

1. **Explicit overrides** — `@router`, `@3b` → CHAT; `@14b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY. Prompts ≥ 601 characters auto-escalate to STRATEGY.
2. **Keyword heuristics** — strat triggers (`architect`, `refactor`, `ansible`, `systemd`, etc.) force STRATEGY; tool triggers (`hardware`, `status`, `deploy`, `git`, `rag`, etc.) force CODE. Short prompts (≤ 4 words) with no known targets default to CHAT.
3. **LLM fallback** — if heuristics are ambiguous, the prompt is sent to `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0` for a single-word classification.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate determines *what the model is allowed to do*. It evaluates the prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No live data needed |
| | `ACTION_AVAILABLE` | Tool exists for this task |
| | `ACTION_MISSING` | No tool can fulfill request |
| `matched_tools` | list of tool names | Which tools to invoke |
| `mutating` | bool | Will this write/change state? |

The gate uses **stem-based keyword scoring** (`_top_candidates`) to pre-filter the top 8 candidate tools from the registry before asking the 3B model for a final classification. It also includes **hard-coded fast paths** — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo` without an LLM call.

A **confirmation flow** is built in: if the previous assistant message offered to create a tool (`"via create_tool if you confirm"`), the gate recognizes affirmative replies (`yes`, `confirm`, `go ahead`, `stage it`) and proceeds accordingly.

### sync_rag.py — Vector Index Pipeline

Keeps a **Qdrant** vector store current by ingesting three sources:

| Source | Path / Method |
|--------|--------------|
| `homelab-iac` repo | `~/homelab-iac` (local) |
| `lab-runner` repo | `~/lab-runner` (local) |
| OtterWiki (`wiki.home`) | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Key behaviors:

- **Incremental hashing** — SHA-256 digests (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed.
- **Allowed extensions** — `.md`, `.yaml`, `.yml`, `.py` only.
- **Skip directories** — `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- **Redaction** — all text passes through `redact_text()` before indexing, preventing secrets from entering the vector store.
- **Stale deletion** — files removed from repos are detected and deleted from the index.
- **Reset mode** — `run(reset=True)` forces a full rebuild.

The RAG endpoint is configured via `RAG_URL` in `config.py`, with the index API at `{RAG_URL}/index`.

### history_budget.py — Context Window Management

Referenced in the pipeline and watched by `_wiki_planner.py`, this module manages how much conversation history is carried forward to the reasoning model, ensuring context stays within the target model's window limits.

---

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module watches the core pipeline files for changes and triggers wiki regeneration:

```
Watched files:
  capability_gate.py, router_triage.py, history_budget.py,
  web.py, runner.py, sync_rag.py
```

When any of these change, the corresponding wiki page (`architecture/02-rag-and-triage.md`) is flagged for rebuild with the RAG query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|-----------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | 3B model endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector store |
| `WIKI_HOST` | `sync_rag.py` | OtterWiki SSH target |

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags the node's `role_badge` as `CONTROL PLANE` or `WORKER` based on whether it is the master node, providing visibility into which machine is running the Tier-0 pipeline.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models in GPU memory so large models can load when needed. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt so the model answers from real data, not just training memory. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **Tier-0** | The first processing layer — lightweight routing/triage that runs before any heavy model is invoked. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:44 AM EST.*
