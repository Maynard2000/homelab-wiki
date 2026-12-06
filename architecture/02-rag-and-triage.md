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
- **Network**: communicates with the local Qwen 2.5-3B inference endpoint via standard `urllib.request` (no external dependencies)

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request is handed to the appropriate model tier, which may invoke **tools** to gather live system data or perform actions. Tools are Python modules under `lab-runner/tools/`, each exposing a `run()` function and metadata (`TOOL_NAME`, `TOOL_DESC`).

### Key Tools in the Pipeline

| Tool | File | Purpose |
|------|------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, push changes in allowed repos, then trigger RAG sync |
| `_wiki_context` | `tools/_wiki_context.py` | Assemble wiki page context from source files and triage logic |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan incremental wiki page generation with file watchers |

### Tool Wiring

- Each tool module defines `TOOL_NAME` and `TOOL_DESC` as module-level constants.
- The `run()` function is the entry point, accepting keyword arguments and returning a status string.
- `git_sync` internally calls `sync_rag.run(reset=False)` after a successful push—this is the **automatic re-index trigger** that keeps the knowledge base fresh after every commit.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool performs **content-hash-based incremental indexing** into a Qdrant vector database running on `orin-nano`. It avoids re-embedding unchanged files, making periodic syncs fast and resource-efficient.

### How It Works (Step by Step)

1. **Document collection** — Walks two repositories (`~/homelab-iac` and `~/lab-runner`), collecting all `.md`, `.yaml`, `.yml`, and `.py` files. Skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Also skips specific files: `inventory.json`, `static/sw.js`.

2. **Hash comparison** — Each file's text is SHA-256 hashed (first 16 hex chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or all files on `reset=True`) are queued for indexing.

3. **Batch upsert** — Changed documents are sent in batches of **15** to the Qdrant indexing endpoint at `http://{ORIN_NANO_HOST}:8002/index` via HTTP POST. The payload is `{"docs": [...], "reset": bool}`. Each doc carries `source`, `path`, and `text` fields.

4. **Cache update** — After successful upsert, the new hash map is written to disk. The return message reports counts: changed docs indexed, chunks upserted, and unchanged files skipped.

### Data Flow Diagram

```
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│  ~/homelab-iac  │────▶│                      │────▶│  Qdrant on      │
│  ~/lab-runner   │     │  sync_rag.py         │     │  orin-nano:8002 │
└─────────────────┘     │  (hash + batch)      │     └─────────────────┘
                        └──────────────────────┘
                                │
                                ▼
                        ~/.cache/raphael_rag_hashes.json
```

### Ports & Endpoints

| Component | Host | Port | Protocol |
|-----------|------|------|----------|
| Raphael Router | localhost | 8085 | HTTP (OpenAI-compat) |
| Qdrant Index API | orin-nano | 8002 | HTTP POST |
| Qwen 2.5-3B (triage LLM) | via ROUTER_URL | (router-managed) | HTTP |

---

## 4. Wiki Planner & Incremental Page Generation (`_wiki_planner.py`)

The wiki planner defines **page specs** with:

- **`slug`** — the output page path
- **`rag_query`** — semantic search query against the Qdrant index
- **`files`** — canonical source files to include as grounding context
- **`watch`** — file paths whose changes trigger regeneration

This means wiki pages are **incrementally regenerated** when watched files change, using both RAG retrieval and direct file inclusion to stay grounded.

---

## 5. End-to-End Request Flow

```
User Prompt
    │
    ▼
classify_tier() ──▶ CHAT / CODE / STRATEGY
    │
    ▼
Tier Model (3B / 14B / 32B)
    │
    ├── invokes tools (sync_rag, git_sync, etc.)
    │
    ▼
Response to User
```

After any `git_sync` commit, `sync_rag` fires automatically, ensuring the next RAG query sees the latest knowledge. The wiki planner watches key files and regenerates documentation pages on change—closing the loop between live infrastructure and self-documenting knowledge.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:11 UTC.*
