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
3. **Short-prompt heuristic** — ≤4 words with no known target → CHAT.
4. **LLM fallback** — sends the prompt (truncated to 500 chars) to `ROUTER_URL` with `max_tokens: 6`, `temperature: 0.0` for deterministic classification.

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
- **ACTION_AVAILABLE** — request to scan, audit, check, or inspect live state *and* a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — user commands an action no tool can perform.

**Tool candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed keywords from the prompt (weight 3 if found in tool name, 2 in description) and context (weight 1), then returns the top-8 matches. This avoids expensive embedding lookups at the gate stage.

**Mutation detection** — the gate flags `mutating: true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit. It also detects confirmation flows (e.g., "yes", "go ahead", "stage it") following a prior assistant offer.

**Hardcoded fast paths** — certain keyword combos bypass the LLM entirely. For example, prompts containing `lesson`, `oom`, `status=9`, `incident`, or `root cause` immediately return `ACTION_AVAILABLE` with `["rag_search", "read_file", "grep_repo"]`.

### sync_rag.py — Vector Index Builder

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|--------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

**Incremental strategy:** SHA-256 hashes (first 16 chars) of each document are cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from Qdrant.

**Filtering rules:**
- Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`
- Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- All text passes through `redact_text()` before indexing (secrets scrubbed)

### history_budget.py — Context Window Management

Referenced in the pipeline and watched by `_wiki_planner.py`, this module manages how much conversation history is carried forward into each prompt, ensuring the context window stays within model limits.

---

## 3. Deployment & Wiring

### Configuration Dependencies

All components import from `config.py`:

| Variable | Used By | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | 3B model endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki |

### Wiki Planner Integration

`_wiki_planner.py` defines the architecture page (`architecture/02-rag-and-triage.md`) with:

- **Watched files:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- **RAG query:** `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`
- **Source files:** all watched files plus `runner.py`

This means any change to these files triggers a wiki regeneration cycle, keeping documentation in sync with code.

### Tool Registry

The capability gate imports `REGISTRY` from `tools/__init__.py`. Each tool entry provides a `name` and `desc` used by `_top_candidates()` for matching. The `sync_rag` tool registers itself with `TOOL_NAME = "sync_rag"` and `TOOL_DESC` describing its rebuild/update behavior.

### Network Flow

```
lab-runner (ROUTER_URL) ──HTTP──→ 3B inference server
lab-runner (RAG_URL)    ──HTTP──→ Qdrant vector DB
lab-runner (WIKI_HOST)  ──SSH───→ OtterWiki container
```

The router endpoint must expose OpenAI-compatible `/models` and `/chat/completions` routes. The capability gate queries `/models` at startup to discover the active model

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:30 PM EST.*
