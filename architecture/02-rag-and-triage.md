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
- **No external dependencies**: uses only `urllib.request` and `json` from the standard library

---

## 2. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps a **Qdrant** vector database on `orin-nano` up to date with the latest content from two canonical Git repositories: `homelab-iac` and `lab-runner`. It is designed to be **incremental**—only changed files are re-indexed, making repeated syncs fast.

### How It Works

| Step | Detail |
|------|--------|
| **File collection** | Recursively walks both repos, filtering to `.md`, `.yaml`, `.yml`, `.py` files. Skips `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`, plus `inventory.json` and `static/sw.js`. |
| **Hash comparison** | Each file's text is SHA-256 hashed (first 16 hex chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only files whose digest changed are queued for indexing. |
| **Batch upsert** | Changed documents are sent in batches of **15** to `http://{ORIN_NANO_HOST}:8002/index` via HTTP POST. The first batch carries `reset: true` if a full rebuild was requested. |
| **Cache update** | After successful indexing, the new hash map is written back to the cache file. |
| **Reset mode** | Passing `reset=True` forces re-indexing of all files regardless of hash state. |

### Return Values

- **No changes**: `"RAG up-to-date: 0 changed files (N checked)."`
- **Success**: `"RAG sync complete: updated X changed doc(s) (Y chunks; Z unchanged)."`
- **Failure**: `"RAG sync failed: <exception>"`

### Wiring

- **Endpoint**: `http://{ORIN_NANO_HOST}:8002/index` (Qdrant ingestion API)
- **Trigger**: Called automatically by `git_sync.py` after every successful commit+push, and can also be invoked directly as a tool.

---

## 3. Git Sync & Tool Loop (`git_sync.py`)

### What It Does

The `git_sync` tool stages, commits, and pushes changes in one of two allowed repositories, then triggers an incremental RAG sync to keep the knowledge base current.

### Allowed Repositories

| Key | Path |
|-----|------|
| `raphael` | `~/lab-runner` |
| `homelab-iac` | `~/homelab-iac` |

### Execution Flow

1. Validates the requested repo name against the allowlist.
2. Runs `git add .` in the target directory.
3. Checks `git diff --cached --quiet`—if no staged changes exist, returns early.
4. Commits with the provided message (default: `"Update via Raphael"`).
5. Pushes to remote with a **15-second timeout**.
6. Calls `sync_rag.run(reset=False)` to incrementally update the Qdrant index.
7. Returns a combined status string including the push output and RAG sync result.

### Data Flow Diagram

```
User Prompt
    │
    ▼
classify_tier()  ──►  CHAT / CODE / STRATEGY
    │
    ▼
Downstream Model (3B / 14B / 32B)
    │
    ▼
Tool Execution (if needed)
    │
    ├── git_sync  ──►  git add/commit/push  ──►  sync_rag  ──►  Qdrant (orin-nano:8002)
    │
    └── Other tools (hardware scan, service restart, etc.)
```

---

## 4. Wiki Planner Integration

The `_wiki_planner.py` module defines **watch lists** that tie file changes to wiki regeneration. For example, changes to `router_triage.py`, `web.py`, `sync_rag.py`, or `git_sync.py` trigger a rebuild of the triage/tool-loop wiki page. This ensures documentation stays in sync with code—closing the loop between the RAG pipeline and the knowledge it serves.

---

## Summary Table

| Component | File | Port/Endpoint | Key Mechanism |
|-----------|------|---------------|---------------|
| Tier Triage | `router_triage.py` | 8085 (router) | Cascading keyword + LLM fallback |
| RAG Sync | `sync_rag.py` | 8002 (Qdrant on orin-nano) | SHA-256 incremental hashing, batch upsert |
| Git Sync | `git_sync.py` | — | git add/commit/push + auto RAG sync |
| Wiki Planner | `_wiki_planner.py` | — | File-watch → page rebuild |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:12 UTC.*
