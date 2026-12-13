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
2. **Keyword triggers** — strategy keywords (`architect`, `refactor`, `ansible`, `playbook`, `systemd`) → STRATEGY; tool keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `gpu`) → CODE.
3. **LLM fallback** — sends the prompt (truncated to 500 chars) to `ROUTER_URL` with `max_tokens: 6`, `temperature: 0.0`, expecting a single-word response.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate determines *what the model is allowed to do*. It evaluates the prompt against the full `REGISTRY` of available tools and returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No live data needed |
| `intent` | `ACTION_AVAILABLE` | Tool exists for this task |
| `intent` | `ACTION_MISSING` | No tool can fulfill request |
| `mutating` | `true`/`false` | Will write/edit/deploy? |

The gate uses **stem-based keyword scoring** (`_top_candidates`) to pre-filter the top 8 tool candidates from the registry before asking the 3B model for final classification. It also includes **hard-coded fast paths** — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo` without LLM consultation.

A special **create-tool flow** detects when the user asks to build a new tool (`"make a tool"`, `"scaffold a tool"`) or confirms a previously offered tool creation (`"yes"`, `"go ahead"`, `"stage it"`), enabling safe two-phase tool staging.

### sync_rag.py — Vector Index Pipeline

Rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `node_modules`, and `qdrant_storage` are skipped. Incremental updates use **SHA-256 hash caching** (`~/.cache/raphael_rag_hashes.json`) — only files whose content digest changed are re-embedded. Deleted files are detected by comparing previous hashes against the current document set and removed from the index.

All document text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list alongside the other pipeline components. Manages how much conversation history is carried forward to prevent context overflow on smaller models.

---

## 3. Deployment & Wiring

### File Locations & Watch Paths

The wiki planner (`_wiki_planner.py`) tracks these files for change detection and auto-regenerates documentation:

```
capability_gate.py
router_triage.py
history_budget.py
web.py
runner.py
tools/sync_rag.py
```

### Configuration Dependencies

| Config Key | Used By | Purpose |
|-----------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | 3B model endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | Remote OtterWiki server |

### RAG Index Endpoint

The sync tool posts to `{RAG_URL}/index` for document upsertion. The hash cache lives at `~/.cache/raphael_rag_hashes.json` and persists across runs for incremental efficiency.

### Wiki Source Collection

OtterWiki documents are collected via SSH to `WIKI_HOST`, reading from `/opt/otterwiki/app-data/repository`. The remote script walks all `.md` files, outputs JSON, and the local process parses and redacts before indexing.

### Telemetry Integration

The telemetry payload (`telemetry_payload.py`) tags nodes with `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — providing operational context that the routing layer can reference.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data |
| **VRAM** | Video RAM — GPU memory; the scarce resource this architecture isolates by keeping small models on it |
| **3B / 14B / 32B** | Parameter count (billions) of a language model; smaller = faster/cheaper but less capable |
| **Tier-0** | The first processing layer; lightweight routing/triage before expensive reasoning |
| **Qdrant** | An open-source vector database used to store and search document embeddings |
| **SHA-256** | A cryptographic hash function; here used to detect file changes efficiently |
| **OpenAI-compatible API** | An HTTP endpoint following the `/chat/completions` and `/models` spec, allowing any model server to be used interchangeably |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:49 AM EST.*
