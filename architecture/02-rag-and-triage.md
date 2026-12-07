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
4. **Short-prompt heuristic** — If the prompt is ≤ 4 words and contains no known target identifiers (hostnames like `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `pi4-worker-01`, `cluster`, `all`, or file extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`) → CHAT
5. **Tool keyword triggers** — "hardware", "ram", "dimm", "motherboard", "spec", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "discover", "service", "node", "gpu", "display", "result", "detail", "show", "output", "list" → CODE
6. **LLM fallback** — If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's OpenAI-compatible endpoint (`ROUTER_URL/chat/completions`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is scanned for the first occurrence of "CHAT", "CODE", or "STRATEGY".
7. **Ultimate fallback** — If the LLM call fails or returns an unrecognizable answer, the function re-checks strategy triggers one last time; if none match, it defaults to **CODE**.

### Wiring

- **Config dependency**: imports `ROUTER_URL` from `config.py` (the base URL of the local LLM router).
- **Network call**: a single `urllib.request` POST to `{ROUTER_URL}/chat/completions`—no external dependencies beyond the Python standard library.
- **Consumed by**: `web.py` (the main request handler), which calls `classify_tier(prompt)` before dispatching to the appropriate model backend.

---

## 2. Incremental RAG Indexing (`sync_rag.py`)

### What It Does

`sync_rag.py` keeps the Qdrant vector database on **orin-nano** up to date with the latest content from two canonical Git repositories: `homelab-iac` and `lab-runner`. It is designed to be **incremental**—only files whose content has changed since the last sync are re-indexed.

### How It Works

| Step | Detail |
|------|--------|
| **Source collection** | Recursively walks `~/homelab-iac` and `~/lab-runner`, selecting only `.md`, `.yaml`, `.yml`, and `.py` files. Skips directories named `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Also skips `inventory.json` and `static/sw.js`. |
| **Hash comparison** | Each file's text is SHA-256 hashed (first 16 hex chars). The hash map is persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only files whose digest differs (or are new) are queued for indexing. |
| **Batch upsert** | Changed documents are sent in batches of 15 to the Qdrant indexing endpoint at `http://{ORIN_NANO_HOST}:8002/index` via HTTP POST. The payload is `{"docs": [...], "reset": bool}`. A `reset=True` flag (only on the first batch) wipes the collection before re-inserting. |
| **Cache update** | After a successful sync, the new hash map is written to disk so the next run can diff against it. |
| **Return value** | A human-readable summary string, e.g., `"RAG sync complete: updated 3 changed doc(s) (12 chunks; 47 unchanged)."` |

### Wiring

- **Config dependency**: imports `ORIN_NANO_HOST` from `config.py` to build the Qdrant endpoint URL.
- **Called by**: `git_sync.py` (automatically after every successful commit+push) and can also be invoked directly as a tool.
- **Network**: POST to port **8002** on orin-nano; 30-second timeout per batch.

---

## 3. Git Sync & Tool Loop (`git_sync.py`)

### What It Does

`git_sync.py` is a tool that stages, commits, and pushes changes in one of two allowed repositories, then triggers an incremental RAG sync.

| Aspect | Detail |
|--------|--------|
| **Allowed repos** | `"raphael"` → `~/lab-runner`; `"homelab-iac"` → `~/homelab-iac` |
| **Operations** | `git add .` → check for staged diff → `git commit -m <message>` → `git push` (15s timeout) → `sync_rag.run(reset=False)` |
| **Safety** | Rejects any repo name not in the allowlist; skips commit if `git diff --cached --quiet` returns 0 (no changes). |
| **Return value** | Confirmation string including push stderr and RAG sync result. |

### The Tool Loop Connection

When the triage classifier routes a prompt to the **CODE** tier, the downstream model (14B/Tactician) can invoke tools—including `git_sync` and `sync_rag`—as part of its execution loop. The tool's `run()` function is called with keyword arguments parsed from the model's structured output. After execution, the result string is fed back to the model for further reasoning or returned to the user.

---

## 4. End-to-End Data Flow

```
User Prompt
    │
    ▼
web.py ──► classify_tier(prompt)     ← router_triage.py
    │              │
    │         returns CHAT / CODE / STRATEGY
    │              │
    ▼              ▼
  Model Dispatch (3B / 14B / 32B)
    │
    ▼ (CODE tier may invoke tools)
  Tool Execution (git_sync, sync_rag, etc.)
    │
    ▼
  git_sync ──► git add/commit/push
    │              │
    │              ▼
    │         sync_rag.run()  ──► Qdrant on orin-nano:8002
    │
    ▼
  Result returned to model / user
```

### Key Ports & Endpoints

| Component | Host | Port | Protocol |
|-----------|------|------|----------|
| LLM Router (triage fallback) | configured via `ROUTER_URL` | varies | HTTP POST `/chat/completions` |
| Qdrant RAG Index | orin-nano | 8002 | HTTP POST `/index` |
| Git Remote | GitHub (or self-hosted) | 22/443 | SSH/HTTPS via `git push` |

### Key Files & Paths

| Path | Purpose |
|------|---------|
| `~/lab-runner/router_triage.py` | Tier classification logic |
| `~/lab-runner/tools/sync_rag.py` | Incremental RAG indexer |
| `~/lab-runner/tools/git_sync.py` | Git commit+push+RAG trigger |
| `~/.cache/raphael_rag_hashes.json` | Persistent hash cache for change detection |
| `~/homelab-iac/` | Infrastructure-as-code repo (indexed) |
| `~/lab-runner/` | Raphael's own codebase (indexed) |

---

## 5. Wiki Planner Integration

The `_wiki_planner.py` module defines a set of **watched page specs** that tie into this pipeline. Each spec lists source files and a `watch` array (e.g., `["router_triage.py", "web.py", "sync_rag.py", "git_sync.py"]`). When those files change in a commit, the wiki planner can regenerate the corresponding documentation page, ensuring the wiki stays synchronized with the codebase—closing the loop between code, knowledge index, and documentation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:45 PM EST.*
