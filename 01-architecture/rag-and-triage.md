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

1. **Explicit overrides** — `@router`/`@3b` forces CHAT; `@14b`/`@tactician` forces CODE; `@32b`/`@strategist`/`@think` or prompts ≥601 chars force STRATEGY.
2. **Keyword triggers** — strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) → STRATEGY; tool keywords (`hardware`, `status`, `deploy`, `rag`, `wiki`, etc.) → CODE.
3. **LLM fallback** — sends a minimal payload (max 6 tokens, temperature 0.0) to `ROUTER_URL/chat/completions` with a 2.5 s timeout.
4. **Default** — falls back to STRATEGY if strategy triggers match, otherwise CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate determines *what the model is allowed to do*. It produces a strict JSON object:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | Whether tools are needed/available |
| `matched_tools` | list of tool names | Which registry tools apply |
| `mutating` | `true`/`false` | Whether the action writes/deploys |
| `missing_capability` | string or `null` | What's unavailable if ACTION_MISSING |

**Tool candidate selection** (`_top_candidates`) uses a lightweight TF-style scorer against the `REGISTRY` dictionary — no embeddings needed. It stems words to 5 characters, scores name matches at 3× and description matches at 2×, then returns the top 8 candidates.

**Hard-coded fast paths** bypass the LLM for common patterns:
- Incident/lesson keywords (`oom`, `status=9`, `root cause`) → auto-match `rag_search`, `read_file`, `grep_repo`.
- Tool creation flows detect `create_tool` confirmation cues from previous assistant messages.

The router model name is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Builder

Rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|--------------|
| `homelab-iac` repo | `~/homelab-iac` (local rglob) |
| `lab-runner` repo | `~/lab-runner` (local rglob) |
| OtterWiki (`wiki.home`) | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; deleted files are detected and removed. Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`. Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.

All collected text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py — Context Window Management

Referenced in the pipeline and watched by `_wiki_planner.py`, this module manages how much conversation history is carried forward to stay within model context limits.

---

## 3. Deployment & Wiring

### Key Endpoints & Configuration

| Config Variable | Purpose |
|----------------|---------|
| `ROUTER_URL` | OpenAI-compatible endpoint for 3B triage/gate model |
| `RAG_URL` | Qdrant instance URL for vector search |
| `WIKI_HOST` | SSH target for OtterWiki document collection |

### File Watch & Wiki Sync

The `_wiki_planner.py` module tracks these files for automatic wiki regeneration:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `tools/sync_rag.py`

When any watched file changes, the planner triggers a wiki page update using the RAG query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`.

### Telemetry

The telemetry payload tags the node role as `CONTROL PLANE` (master) or `WORKER` based on the `is_master` flag, ensuring the routing layer is always associated with the control-plane node.

### RAG Index Endpoint

The sync tool posts to `{RAG_URL}/index` for bulk upsert operations. The node label is resolved from `inventory.json` by matching the `RAG_URL` hostname to a known node entry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|------------------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt so the model answers from real data, not just training memory. |
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory so large models aren't competing for space. |
| **3B / 14B / 32B** | Parameter count of a language model (3 billion, 14 billion, 32 billion). Smaller = faster and cheaper but less capable. |
| **Tier-0** | The first processing layer — routing/triage — that runs before any "real" model sees the prompt. |
| **Qdrant** | An open-source vector database used to store document embeddings for similarity search. |
| **TF-style scorer** | A simple term-frequency scoring method — counts how often keywords appear in tool names/descriptions to rank relevance without needing embeddings. |
| **SHA-256** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:24 AM EST.*
