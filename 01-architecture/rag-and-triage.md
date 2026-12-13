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

1. **Explicit overrides** — `@router`, `@3b` → CHAT; `@14b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY.
2. **Keyword triggers** — `architect`, `refactor`, `ansible`, `systemd` → STRATEGY; `hardware`, `status`, `deploy`, `git` → CODE.
3. **Length rule** — prompts ≥ 601 characters auto-escalate to STRATEGY.
4. **LLM fallback** — sends the prompt (truncated to 500 chars) to `ROUTER_URL/chat/completions` with `max_tokens: 6`, `temperature: 0.0`, asking for a single-word answer.

If the LLM call fails or times out (2.5 s), a final keyword-based fallback defaults to STRATEGY or CODE.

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
- **ACTION_AVAILABLE** — the request needs live data (scan, audit, check, inspect) *and* a matching tool exists in the `REGISTRY`.
- **ACTION_MISSING** — user commands an action no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The gate uses a **candidate shortlisting** function (`_top_candidates`) that scores every tool in `REGISTRY` against the prompt and prior context using stem-matching (5-character prefixes), then passes the top 8 candidates to the 3B model for final classification.

### sync_rag.py — Vector Index Pipeline

Keeps a **Qdrant** vector store current with three sources:

| Source | Path / Method |
|--------|--------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is hashed (SHA-256, first 16 chars) and compared against a local cache (`~/.cache/raphael_rag_hashes.json`) for **incremental updates** — only changed or new files are re-indexed. Deleted files are detected and removed from the index. All text passes through `redact_text()` before indexing to strip secrets.

The index endpoint is `RAG_URL/index`. The node label is resolved from `inventory.json` for human-readable logging.

### history_budget.py — Context Window Management

Referenced in `_wiki_planner.py` watch lists alongside the other pipeline components. Manages how much conversation history is carried forward into each model call, ensuring the context window is not exceeded.

---

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a wiki page slug `architecture/02-rag-and-triage.md` that watches all pipeline files:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `tools/sync_rag.py`

When any of these files change, the wiki planner flags the page for regeneration, keeping documentation in sync with code.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|-----------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | 3B model endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector store |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki |

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags the node with a `role_badge` of `CONTROL PLANE` (master) or `WORKER`, reflecting the 3-tier asymmetric inference architecture where the control plane handles routing and triage.

### Tool Registry Integration

The capability gate imports `REGISTRY` from `tools/__init__.py`. Each tool entry provides a `desc` field used for candidate matching. The tool registry page (`tools/03-tool-registry.md`) watches the `tools/` directory and references `router_triage.py` for its source context.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt so the model can answer with grounded, up-to-date facts. |
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on a GPU so large models can use the rest. |
| **3B / 14B / 32B** | Parameter counts (3 billion, 14 billion, 32 billion) of a language model. Smaller = faster and less memory; larger = deeper reasoning. |
| **Qdr

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:03 AM EST.*
