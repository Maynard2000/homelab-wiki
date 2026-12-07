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
6. **LLM fallback** — If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's OpenAI-compatible endpoint (`ROUTER_URL/chat/completions`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.
7. **Final fallback** — If the LLM call fails or returns an unparseable result, the function re-checks strategy triggers and defaults to **CODE**.

### Key Design Decisions

- **Zero-latency fast path**: Steps 1–5 are pure string matching—no network calls—so most prompts are classified in microseconds.
- **Deterministic LLM call**: `temperature: 0.0` and `max_tokens: 6` ensure the fallback model returns a single word with no variance.
- **Graceful degradation**: The `try/except` around the HTTP call means a router outage never blocks request handling; the function falls through to the final heuristic.

---

## 2. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

`sync_rag.py` keeps the Qdrant vector database on **orin-nano** in sync with the canonical Git repositories (`homelab-iac` and `lab-runner`). It performs **incremental updates**—only files whose content has changed since the last sync are re-indexed.

### How It Works

| Step | Detail |
|------|--------|
| **Source collection** | Recursively walks `~/homelab-iac` and `~/lab-runner`, collecting files with extensions `.md`, `.yaml`, `.yml`, `.py`. Skips directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Also skips `inventory.json` and `static/sw.js`. |
| **Hash comparison** | Each file's text is SHA-256 hashed (first 16 hex chars). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only files whose digest differs from the cache are queued for indexing. |
| **Batch upsert** | Changed documents are sent in batches of 15 to `http://{ORIN_NANO_HOST}:8002/index` via POST with a JSON payload `{"docs": [...], "reset": bool}`. The first batch carries `reset: true` if a full rebuild was requested. |
| **Cache update** | After successful indexing, the new hash map is written to disk, ensuring the next run only processes files changed since then. |

### Reset vs. Incremental

- **Incremental** (`reset=False`, default): Only changed files are sent. Returns a summary like *"RAG sync complete: updated 3 changed doc(s) (12 chunks; 47 unchanged)."*
- **Full reset** (`reset=True`): The first batch includes `"reset": true`, instructing the Qdrant endpoint to wipe the collection before inserting. Useful after schema changes or embedding model upgrades.

### Wiring

```
sync_rag.run()
  ├── reads ~/homelab-iac/**/*.{md,yaml,yml,py}
  ├── reads ~/lab-runner/**/*.{md,yaml,yml,py}
  ├── compares SHA-256 digests against ~/.cache/raphael_rag_hashes.json
  └── POSTs batches → http://{ORIN_NANO_HOST}:8002/index
```

---

## 3. Git Sync & RAG Coupling (`git_sync.py`)

### What It Does

`git_sync.py` is a tool that stages, commits, and pushes changes in either the `lab-runner` (aliased as "raphael") or `homelab-iac` repository. Crucially, **after a successful push it automatically triggers `sync_rag.run(reset=False)`**, ensuring the vector index reflects the just-pushed state.

### Execution Flow

1. Validates the repo name against `ALLOWED_REPOS` (`raphael` → `~/lab-runner`, `homelab-iac` → `~/homelab-iac`).
2. Runs `git add .` in the target directory.
3. Checks `git diff --cached --quiet`—if no staged changes exist, returns early.
4. Commits with the provided message (default: "Update via Raphael").
5. Pushes with a 15-second timeout.
6. Calls `sync_rag_run(reset=False)` to incrementally update the RAG index.
7. Returns a combined status string including the push output and RAG sync result.

### Why This Coupling Matters

Without this hook, the RAG index would drift behind the canonical source. Every write operation through Raphael's tool loop automatically propagates to the knowledge base, eliminating manual re-indexing.

---

## 4. Wiki Planner Integration (`_wiki_planner.py`)

The wiki planner defines structured page-generation tasks. Each entry specifies:

- A **slug** (output page path), **title**, and **RAG query** for retrieval.
- A list of **source files** to include as context.
- A **watch list** of files that, when changed, should trigger regeneration.

For example, the triage/tool-loop page watches `router_triage.py`, `web.py`, `sync_rag.py`, and `git_sync.py`—meaning any edit to those files flags the wiki page for refresh.

---

## 5. End-to-End Data Flow

```
User Prompt
    │
    ▼
classify_tier()  ──► CHAT / CODE / STRATEGY
    │
    ▼
Downstream Model (3B / 14B / 32B)
    │
    ▼  (if tool call needed)
Tool Execution (e.g., git_sync, sync_rag, SSH, etc.)
    │
    ▼  (git_sync triggers)
sync_rag.run()  ──► Qdrant on orin-nano:8002
    │
    ▼
Knowledge base updated for next retrieval
```

This closed loop ensures Raphael's answers are always grounded in the latest infrastructure state, while the triage classifier keeps latency low by routing simple queries to the fastest model.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:04 AM EST.*
