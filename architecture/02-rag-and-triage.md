# Triage, Tool Loop & Incremental RAG Pipeline

## Overview

Raphael's request-handling architecture rests on three tightly coupled subsystems: the **tier triage classifier**, the **tool execution loop**, and the **incremental RAG indexing pipeline**. Together they ensure every user prompt is routed to the right model tier, executed with the appropriate tools, and kept in sync with the latest knowledge base. This deep-dive explains what each component does, how it is wired, and how data flows between them.

---

## 1. Tier Triage Classifier (`router_triage.py`)

### What It Does

The triage classifier is the first gate every incoming prompt passes through. It assigns exactly one tier—**CHAT**, **CODE**, or **STRATEGY**—which determines which downstream model handles the request.

| Tier | Target Model | Use Case |
|------|-------------|----------|
| CHAT | Qwen 2.5-3B (fast) | Greetings, acknowledgments, simple conversation |
| CODE | 14B / Tactician | Single-file scripts, shell commands, syntax fixes, git operations |
| STRATEGY | 32B/35B / Strategist | Architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis |

### Classification Logic (Ordered)

The `classify_tier()` function uses a cascading decision chain:

1. **Explicit mentions** — `@router`, `@3b` → CHAT; `@14b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY
2. **Prompt length** — ≥ 601 characters → STRATEGY (long prompts imply complexity)
3. **Strategy keyword triggers** — "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" → STRATEGY
4. **Tool keyword triggers** — "hardware", "ram", "dimm", "motherboard", "spec", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "discover", "service", "node", "gpu", "display", "result", "detail", "show", "output", "list" → CODE
5. **LLM fallback** — If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's OpenAI-compatible endpoint (`ROUTER_URL/chat/completions`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The system prompt instructs the model to reply with only one word.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, a secondary keyword check defaults to STRATEGY or CODE.

### Deployment

- **Service**: `raphael-router.service` on port **8085**
- **Config dependency**: imports `ROUTER_URL` from `config.py`
- **Network**: communicates with the local LLM inference server via standard OpenAI-compatible `/chat/completions` API

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request is handed to the appropriate model tier, which may invoke **tools** to gather live system data or perform actions. Tools are Python modules under `lab-runner/tools/`, each exposing a `run()` function and metadata (`TOOL_NAME`, `TOOL_DESC`).

### Key Tools in the Pipeline

| Tool | File | Purpose |
|------|------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, and push changes in allowed repos |
| `_wiki_context` | `tools/_wiki_context.py` | Generate wiki page context from source files and RAG queries |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan and orchestrate wiki page generation with file watching |

### Tool Wiring

- **`git_sync`** calls `sync_rag.run(reset=False)` after a successful push, ensuring the RAG index stays current with the latest committed state.
- **`_wiki_planner`** defines page specs with `slug`, `title`, `rag_query`, `files`, and `watch` lists. It reads canonical source files (e.g., `router_triage.py`, `web.py`, `sync_rag.py`) and feeds them alongside RAG query results into page generation.
- **`_wiki_context`** assembles context blocks by combining extracted tool catalogs, triage logic, and documentation bundles.

### Data Flow

```
User Prompt → classify_tier() → Tier Model → Tool Invocation → run() → Response
                                                    ↓
                                              sync_rag (if git_sync)
```

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps a **Qdrant** vector database on `orin-nano` up to date with the latest content from two canonical Git repositories: `homelab-iac` and `lab-runner`. It uses SHA-256 hashing to detect changed files and only re-indexes what's new or modified.

### How It Works

1. **Document Collection** — `_collect_repo_docs()` walks both repos recursively, filtering by:
   - **Allowed extensions**: `.md`, `.yaml`, `.yml`, `.py`
   - **Skip directories**: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
   - **Skip files**: `inventory.json`, `static/sw.js`

2. **Hash Comparison** — Each document's text is hashed (SHA-256, first 16 chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or all files on `reset=True`) are queued for indexing.

3. **Batch Upsert** — Changed documents are sent in batches of **15** to the Qdrant index endpoint at `http://{ORIN_NANO_HOST}:8002/index` via POST with a JSON payload `{"docs": [...], "reset": bool}`. Each doc carries `source`, `path`, and `text` fields.

4. **Cache Update** — After successful indexing, the new hash map is written to disk for the next incremental run.

### Deployment Details

| Component | Detail |
|-----------|--------|
| **Index endpoint** | `http://{ORIN_NANO_HOST}:8002/index` |
| **Hash cache** | `~/.cache/raphael_rag_hashes.json` |
| **Batch size** | 15 documents per request |
| **Timeout** | 30 seconds per batch |
| **Trigger** | Called by `git_sync` after push, or manually via tool invocation |
| **Reset mode** | Full re-index when `reset=True` (clears and rebuilds) |

---

## 4. How It All Wires Together

```
┌─────────────────────────────────────────────────────────┐
│                    User Prompt                          │
└──────────────────────┬──────────────────────────────────┘
                       ▼
            ┌─────────────────────┐
            │  classify_tier()   │  ← router_triage.py
            │  (keyword + LLM)   │
            └──────────┬──────────┘
                       ▼
         ┌─────────────────────────────┐
         │  Tier Model (3B/14B/32B)    │
         │  may invoke tools           │
         └──────────────┬──────────────┘
                        ▼
         ┌─────────────────────────────┐
         │  Tool: git_sync             │
         │  → git add/commit/push      │
         │  → sync_rag.run()           │
         └──────────────┬──────────────┘
                        ▼
         ┌─────────────────────────────┐
         │  Qdrant on orin-nano:8002   │
         │  incremental upsert         │
         └─────────────────────────────┘
```

The **wiki planner** (`_wiki_planner.py`) sits alongside this loop, watching key files (`router_triage.py`, `web.py`, `sync_rag.py`, `git_sync.py`) and regenerating wiki pages when changes are detected. It pulls from both the canonical source files and the RAG index to produce up-to-date documentation automatically.

---

## Summary Table

| Subsystem | Key File | Port/Endpoint | Trigger |
|-----------|----------|---------------|---------|
| Tier Triage | `router_triage.py` | 8085 (router service) | Every incoming prompt |
| Tool Loop | `tools/*.py` | N/A (in-process) | Model tool invocation |
| RAG Sync | `sync_rag.py` | 8002 (Qdrant on orin-nano) | After git push or manual |
| Wiki Planner | `_wiki_planner.py` | N/A | File watch changes |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:14 UTC.*
