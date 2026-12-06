# Triage, Tool Loop & Incremental RAG Pipeline

## Overview

This page documents the three interconnected subsystems that form the backbone of Raphael's request-handling architecture: the **tier triage classifier**, the **tool execution loop**, and the **incremental RAG indexing pipeline**. Together they ensure every user prompt is routed to the right model tier, executed with the appropriate tools, and kept in sync with the latest knowledge base.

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

- **Service**: `raphael-router.service` on port **8085** (defined in `profile_infra.yaml`)
- **Host**: Orin Nano (memory-rag-host)
- **Config dependency**: `ROUTER_URL` is imported from `config.py`

---

## 2. Tool Execution Loop

### What It Does

Tools are callable functions that Raphael invokes on behalf of the user. Each tool module exports a `TOOL_NAME`, `TOOL_DESC`, and a `run()` function. The tool loop is triggered when the triage classifier routes a prompt to the **CODE** or **STRATEGY** tier—the downstream model then selects and invokes the appropriate tool.

### Key Tools in the Pipeline

| Tool | Module | Purpose |
|------|--------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, and push changes in allowed repos |
| `_wiki_context` | `tools/_wiki_context.py` | Generate wiki page context from source files |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan incremental wiki page generation with RAG queries |

### Tool Wiring

- **`git_sync`** calls `sync_rag.run(reset=False)` after a successful push, creating a tight coupling: every git commit automatically triggers a RAG re-index.
- **`_wiki_planner`** defines a list of wiki page specs, each with a `slug`, `title`, `rag_query`, source `files`, and `watch` list. It reads canonical source files and feeds them alongside RAG query results into page generation.
- **`_wiki_context`** assembles extracted tool catalogs and source code (e.g., `router_triage.py`) into structured context blocks for wiki generation.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps a **Qdrant** vector database up to date with the latest content from two canonical Git repositories: `homelab-iac` and `lab-runner`. It uses SHA-256 hashing to detect changed files and only re-indexes what's new or modified.

### How It Works (Step by Step)

1. **Collect documents** — `_collect_repo_docs()` walks both repos recursively, filtering to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`) and skipping directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. It also skips `inventory.json` and `static/sw.js` by explicit path exclusion.

2. **Hash comparison** — Each document's text is hashed with SHA-256 (truncated to 16 hex chars). The previous hashes are loaded from `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or all files if `reset=True`) are queued for indexing.

3. **Batch upsert** — Changed documents are sent in batches of **15** to the Qdrant index endpoint at `http://{ORIN_NANO_HOST}:8002/index` via HTTP POST. The first batch carries `reset: true` if a full rebuild was requested. Each request has a **30-second timeout**.

4. **Cache update** — After successful upsert, the new hash map is written back to `~/.cache/raphael_rag_hashes.json`.

### Data Flow Diagram

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  homelab-iac/   │     │                  │     │                 │
│  lab-runner/    │────▶│  sync_rag.py     │────▶│  Qdrant :8002   │
│  (Git repos)    │     │  (hash diff)     │     │  (Orin Nano)    │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                │
                                ▼
                        ~/.cache/raphael_rag_hashes.json
```

### Deployment Details

| Component | Detail |
|-----------|--------|
| Index endpoint | `http://{ORIN_NANO_HOST}:8002/index` |
| Hash cache | `~/.cache/raphael_rag_hashes.json` |
| Batch size | 15 documents per HTTP request |
| Timeout | 30 seconds per batch |
| Allowed extensions | `.md`, `.yaml`, `.yml`, `.py` |
| Triggered by | Manual invocation or automatically after `git_sync` push |

---

## 4. How It All Wires Together

### End-to-End Request Flow

```
User Prompt
    │
    ▼
classify_tier() ──▶ CHAT ──▶ Qwen 2.5-3B (direct reply)
    │
    ├──▶ CODE ──▶ 14B/Tactician ──▶ Tool invocation (sync_rag, git_sync, etc.)
    │
    └──▶ STRATEGY ──▶ 32B/35B/Strategist ──▶ Complex multi-step execution
```

### Git → RAG Sync Chain

When `git_sync` completes a push:

1. `git add .` → `git commit -m <msg>` → `git push` (15s timeout)
2. Immediately calls `sync_rag.run(reset=False)`
3. `sync_rag` diffs file hashes, upserts changed docs to Qdrant
4. Hash cache updated

This ensures the RAG index never lags behind the canonical source by more than one request cycle.

### Wiki Generation Pipeline

The `_wiki_planner` module defines incremental page specs that combine:
- **Source files** read directly from disk (e.g., `router_triage.py`, `web.py`, `sync_rag.py`)
- **RAG queries** against Qdrant for semantic context
- **Watch lists** to detect which source files trigger regeneration

This creates a self-documenting system where wiki pages stay synchronized with code changes through the same hash-diff mechanism used by the RAG pipeline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:17 UTC.*
