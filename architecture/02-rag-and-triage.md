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
7. **Final fallback** — If the LLM call fails or returns no recognizable tier, the function re-checks strategy triggers and defaults to **CODE**.

### Key Implementation Details

- **No external dependencies** — uses only `json`, `urllib.request`, and the `ROUTER_URL` from `config.py`.
- **System prompt** — a compact instruction (`TRIAGE_SYSTEM`) tells the 3B model to reply with exactly one word.
- **Fail-safe** — the entire LLM call is wrapped in a `try/except`; any network or parse error silently falls through to the final heuristic.

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request is forwarded to the appropriate model. If the model decides a tool is needed, the tool loop executes it and feeds the result back. Tools are Python modules in `lab-runner/tools/`, each exposing a `TOOL_NAME`, `TOOL_DESC`, and a `run()` function.

### Key Tools in the Pipeline

| Tool | File | Purpose |
|------|------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, push changes in allowed repos, then trigger RAG sync |
| `_wiki_context` | `tools/_wiki_context.py` | Assemble wiki page context from source files and RAG queries |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan and orchestrate wiki page generation with file watches |

### Tool Wiring

- **`git_sync`** accepts a `repo` argument (`"raphael"` or `"homelab-iac"`), maps it to a local path (`~/lab-runner` or `~/homelab-iac`), runs `git add .`, checks for staged changes via `git diff --cached --quiet`, commits, pushes (15-second timeout), and then **chains into `sync_rag.run(reset=False)`** to keep the RAG index current after every push.
- **`_wiki_planner`** defines page specs with `slug`, `title`, `rag_query`, source `files`, and `watch` lists. It monitors files like `router_triage.py`, `web.py`, `sync_rag.py`, and `git_sync.py` for changes that would warrant wiki regeneration.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps a **Qdrant** vector database on `orin-nano` (port **8002**) up to date with the latest content from two canonical Git repositories: `homelab-iac` and `lab-runner`. It is designed to be **incremental**—only changed files are re-indexed.

### How It Works

| Step | Detail |
|------|--------|
| **Source collection** | Recursively scans both repos for `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`, and specific files like `inventory.json` and `static/sw.js`. |
| **Hash comparison** | Each file's text is SHA-256 hashed (first 16 hex chars). Previous hashes are cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or all files on `reset=True`) are queued for indexing. |
| **Batch upsert** | Changed documents are sent in batches of **15** to `http://{ORIN_NANO_HOST}:8002/index` via POST with a JSON payload `{"docs": [...], "reset": bool}`. Each doc carries `source`, `path`, and `text`. |
| **Cache update** | After successful upserts, the new hash map is written to disk for the next incremental run. |
| **Return message** | Reports counts: changed files indexed, chunks upserted, and unchanged files skipped. |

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
    ├── Tool call? ──► git_sync ──► sync_rag ──► Qdrant (orin-nano:8002)
    │                                          │
    │                                          ▼
    │                                   Hash cache updated
    │                                   (~/.cache/raphael_rag_hashes.json)
    │
    ▼
Response to User
```

### Deployment & Ports

| Component | Host | Port | Protocol |
|-----------|------|------|----------|
| Router (LLM inference) | Configured via `ROUTER_URL` | — | HTTP (OpenAI-compatible) |
| Qdrant vector DB | `orin-nano` | **8002** | HTTP POST `/index` |
| Hash cache | Local (ai-master) | — | JSON file at `~/.cache/raphael_rag_hashes.json` |

### Integration Points

- **`git_sync` → `sync_rag`**: Every successful git push automatically triggers an incremental RAG sync, ensuring the knowledge base never lags behind the source of truth.
- **`_wiki_planner` → source files**: The wiki planner watches `router_triage.py`, `sync_rag.py`, and `git_sync.py` among others, regenerating documentation pages when these core files change.
- **`_wiki_context` → RAG + source**: Wiki generation pulls both live source files and RAG query results to produce grounded, comprehensive documentation.

---

## Summary

The three subsystems form a closed loop: triage routes requests, tools execute actions, and the RAG pipeline keeps knowledge current. The incremental design—hash-based change detection, batched upserts, and automatic chaining from git pushes—ensures the system stays in sync with minimal overhead.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:57 PM EST.*
