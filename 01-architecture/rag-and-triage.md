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

1. **Explicit overrides** — `@router`/`@3b` forces CHAT; `@14b`/`@tactician` forces CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompts ≥601 chars force STRATEGY.
2. **Keyword triggers** — `strat_triggers` (architect, refactor, playbook, systemd…) → STRATEGY; `tool_triggers` (hardware, status, deploy, git…) → CODE.
3. **Short-prompt heuristic** — ≤4 words with no known host/file target → CHAT.
4. **LLM fallback** — sends the prompt (truncated to 500 chars) to `ROUTER_URL/chat/completions` with `max_tokens: 6`, `temperature: 0.0`, asking for a single-word answer.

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

- **REASONING** — purely conceptual questions, math, standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — request to scan, audit, check, inspect live state AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — user commands an external action no tool can perform.

**Tool candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context words (weight 1), then returns the top 8 tools from `REGISTRY`.

**Mutation detection** — `mutating: true` is set only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Special-case shortcuts** — the gate includes hardcoded fast-paths for common patterns (e.g., incident/OOM keywords auto-match `rag_search`, `read_file`, `grep_repo`; wiki curation keywords auto-match `curate_wiki`).

### sync_rag.py — Vector Index Builder

Rebuilds or incrementally updates the **Qdrant** RAG index from three sources:

| Source | Path / Method |
|--------|--------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or new/deleted files) are re-indexed. A `reset=True` flag forces a full rebuild.

**Filtering rules:**

- Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`
- Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- All text passes through `redact_text()` before indexing (secrets scrubbed)

### history_budget.py — Context Window Management

Referenced in the pipeline and watched by `_wiki_planner.py`, this module manages how much conversation history is carried forward into each prompt, ensuring the context window is not exceeded by stale turns.

---

## 3. Deployment & Wiring

### Endpoints & Ports

| Service | Config Key | Protocol |
|---------|-----------|----------|
| Router (3B) | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant (RAG) | `RAG_URL` | HTTP REST |
| Wiki host | `WIKI_HOST` | SSH |

All three are defined in `config.py` and consumed by their respective modules.

### Wiki Planner Integration

`_wiki_planner.py` defines the architecture page (`architecture/02-rag-and-triage.md`) with:

- **Watched files:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- **RAG query:** `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`
- **Source files:** all six watched files plus `tools/sync_rag.py`

When any watched file changes, the wiki planner flags this page for regeneration, ensuring documentation stays in sync with code.

### Tool Registry Dependency

Both `capability_gate.py` and `router_triage.py` import from `config.py` and the tool `REGISTRY`. The registry is the single source of truth for available tools — adding a new tool to `REGISTRY` automatically makes it available for capability gate matching without modifying gate logic.

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags the master node with `role_badge: "CONTROL PLANE"`, reflecting the Tier-0 routing role this subsystem plays in the cluster hierarchy.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|-----------|
| **Tier-0** | The first processing layer; lightweight routing/triage before heavy models engage. |
| **VRAM** | Video RAM — GPU memory. "VRAM isolation" means keeping small models on minimal GPU memory so larger models can use the rest. |
| **3B / 14B / 32B** | Parameter count (billions) of a language model. Smaller = faster/cheaper but less capable. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:09 AM EST.*
