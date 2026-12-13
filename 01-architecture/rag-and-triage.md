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
- **CODE** — single-file scripts, shell commands, status checks, git/file operations.
- **STRATEGY** — architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis.

The classifier uses a **three-layer fallback**:

1. **Explicit directives** — `@router`, `@3b` → CHAT; `@14b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY. Prompts ≥ 601 characters auto-escalate to STRATEGY.
2. **Keyword heuristics** — strategy triggers (`architect`, `refactor`, `ansible`, `playbook`, `systemd`), tool triggers (`hardware`, `ram`, `status`, `deploy`, `rag`, `wiki`, `gpu`), and known host targets (`ai-master`, `z170n`, `agx-orin`, `pihole`, `sandbox`).
3. **3B model inference** — if heuristics are ambiguous, the prompt is sent to `qwen2.5-3b-instruct` with a strict system prompt requesting a single-word answer (max 6 tokens, temperature 0.0, timeout 2.5s).

### capability_gate.py — Intent & Tool Matching

Evaluates the prompt against the **tool registry** (`tools.REGISTRY`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true/false,
  "missing_capability": "description or null"
}
```

The gate uses two mechanisms:

- **`_top_candidates()`** — a lightweight TF-style scorer that tokenizes the prompt (minus stop words), stems words to 5 characters, and scores each tool's name + description for overlap. Returns the top 8 candidates.
- **`GATE_PROMPT`** — a structured classification prompt sent to the 3B router model, which outputs strict JSON.

Hard-coded shortcuts bypass the model for known patterns: incident-related keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`. Tool creation flows detect cues like `"make a tool"` or confirmation phrases like `"yes"`, `"go ahead"`, `"stage it"`.

### sync_rag.py — Vector Index Builder

Rebuilds or incrementally updates the **Qdrant** RAG index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` via SSH | Remote `run_ssh` to `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. All text passes through `redact_text()` before indexing to strip secrets.

Incremental updates use a **SHA-256 hash cache** stored at `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed; stale entries (deleted files) are removed from Qdrant.

### history_budget.py — Context Window Management

Referenced in the watch list and wiki planner but not fully shown in the canonical files. Its role is to manage how much conversation history is carried forward, ensuring the context window stays within model limits.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Component | Endpoint | Protocol |
|-----------|----------|----------|
| Router model | `ROUTER_URL` (from `config.py`) | HTTP (OpenAI-compat) |
| Qdrant RAG | `RAG_URL` (from `config.py`) | HTTP |
| Wiki host | `WIKI_HOST` (from `config.py`) | SSH |

All URLs are centralized in `config.py`. The router model is discovered dynamically via `GET {ROUTER_URL}/models`, falling back to `qwen2.5-3b-instruct` if unreachable.

### File Watch & Wiki Sync

The `_wiki_planner.py` defines a **watch list** for automated wiki regeneration. The architecture page (`architecture/02-rag-and-triage.md`) watches:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

When any watched file changes, the wiki planner triggers a RAG query and regenerates the corresponding wiki page.

### RAG Index Sync

The `sync_rag` tool is invoked as a lab-runner tool (registered in `REGISTRY`). It can run in two modes:

- **Incremental** (default) — compares SHA-256 hashes against the cache, indexes only changed files, deletes stale entries.
- **Full reset** (`reset=True`) — re-indexes everything from scratch.

The index endpoint is `{RAG_URL}/index`. Wiki documents are fetched via SSH with a 12-second timeout and 4-second connect timeout, tagged `rag_wiki`.

### Telemetry

The `telemetry_payload.py` module tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational context that feeds into the triage and capability decisions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector database and injected into the LLM prompt to ground answers in real data. |
| **TF** | Term Frequency — a simple scoring method that counts how often query terms appear in a document or description. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:13 PM EST.*
