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
- **Config dependency**: `ROUTER_URL` imported from `config.py`

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request enters the tool loop. Tools are Python modules under `lab-runner/tools/` that expose a `run()` function. The loop selects the appropriate tool based on the prompt's intent and executes it, returning structured output.

### Key Tools in the Pipeline

| Tool | File | Purpose |
|------|------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, and push changes in allowed repos |
| `_wiki_context` | `tools/_wiki_context.py` | Extract tool catalog and triage logic for wiki generation |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan incremental wiki page updates with RAG queries and file watches |

### Tool Wiring

- **`git_sync`** calls `sync_rag.run(reset=False)` after a successful push, ensuring the RAG index stays current with the latest committed state.
- **`_wiki_planner`** defines page specs with `watch` lists (e.g., `["router_triage.py", "web.py", "sync_rag.py", "git_sync.py"]`) and `rag_query` strings, enabling incremental wiki regeneration when source files change.
- **Allowed repos** for `git_sync`: `raphael` → `~/lab-runner`, `homelab-iac` → `~/homelab-iac`. Only these two repos can be committed/pushed.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps the Qdrant vector database on Orin Nano up-to-date with the canonical Git repositories. It uses SHA-256 hashing to detect changed files and only re-indexes documents whose content has actually changed.

### How It Works

1. **Document collection** — Walks `~/homelab-iac` and `~/lab-runner` recursively, collecting files with extensions `.md`, `.yaml`, `.yml`, `.py`. Skips directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Also skips `inventory.json` and `static/sw.js`.
2. **Hash comparison** — Computes a SHA-256 digest (first 16 hex chars) of each file's text content. Compares against a local cache at `~/.cache/raphael_rag_hashes.json`.
3. **Selective upsert** — Only files whose digest changed (or all files if `reset=True`) are sent to the Qdrant index endpoint.
4. **Batched upload** — Documents are sent in batches of 15 to `http://{ORIN_NANO_HOST}:8002/index` via POST with a 30-second timeout.
5. **Cache update** — After successful sync, the hash cache is written back to disk.

### Data Flow

```
Git repos (homelab-iac, lab-runner)
        │
        ▼
  _collect_repo_docs()  ──►  SHA-256 hash comparison
        │                           │
        ▼                           ▼
  Changed docs only         ~/.cache/raphael_rag_hashes.json
        │
        ▼ (batches of 15)
  POST http://orin-nano:8002/index
        │
        ▼
  Qdrant vector DB (on Orin Nano)
```

### Deployment Details

| Component | Detail |
|-----------|--------|
| Index endpoint | `http://{ORIN_NANO_HOST}:8002/index` |
| Hash cache path | `~/.cache/raphael_rag_hashes.json` |
| Allowed extensions | `.md`, `.yaml`, `.yml`, `.py` |
| Batch size | 15 documents per request |
| Timeout | 30 seconds per batch |
| Trigger | Called by `git_sync` after push, or manually via tool invocation |

---

## 4. How It All Wires Together

```
User Prompt
    │
    ▼
classify_tier()  ──►  CHAT / CODE / STRATEGY
    │
    ▼
Tier-specific model handles request
    │
    ▼ (if tool needed)
Tool loop executes (sync_rag, git_sync, etc.)
    │
    ▼ (if git_sync)
git push  ──►  sync_rag.run(reset=False)
                    │
                    ▼
              Incremental Qdrant update
```

The system is designed for **minimal latency and minimal redundant work**: triage uses fast keyword matching before falling back to a 2.5s LLM call, and RAG sync only touches files that actually changed. The `git_sync` tool closes the loop by triggering a RAG re-index immediately after any commit, ensuring the knowledge base never lags behind the source of truth.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:31 UTC.*
