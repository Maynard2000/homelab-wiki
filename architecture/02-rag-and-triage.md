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
6. **LLM fallback** — If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's OpenAI-compatible endpoint (`ROUTER_URL/chat/completions`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is scanned for the first occurrence of CHAT, CODE, or STRATEGY.
7. **Hard default** — If the LLM call fails or returns an unrecognised word, the function falls back to a final strategy-keyword check; if nothing matches, it defaults to **CODE**.

### Wiring

- **Config dependency**: imports `ROUTER_URL` from `config.py` (the base URL of the local LLM router).
- **Network call**: a single `urllib.request` POST to `{ROUTER_URL}/chat/completions`—no external dependencies, no async.
- **Consumers**: the triage result is consumed by the main request handler (`web.py`) to select the downstream model and tool set.

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request may invoke one or more **tools**—Python modules under `lab-runner/tools/` that perform real actions (SSH into hosts, run Ansible, sync Git, query RAG). Each tool exposes a `run()` function and declares `TOOL_NAME` and `TOOL_DESC` metadata.

### Key Tools in the Pipeline

| Tool | File | Purpose |
|------|------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, push changes in `lab-runner` or `homelab-iac` |
| `_wiki_context` | `tools/_wiki_context.py` | Assemble wiki page context from canonical files and RAG queries |
| `_wiki_planner` | `tools/_wiki_planner.py` | Define wiki page slugs, RAG queries, watched files, and source file lists |

### Tool Loop Flow

1. The triage tier determines which model handles the prompt.
2. The model may request tool calls (function-calling).
3. The runner dispatches to the matching tool's `run()` function.
4. Tool results are returned as strings and fed back to the model for final response generation.

### `git_sync` — Details

- **Allowed repos**: `raphael` (→ `~/lab-runner`) and `homelab-iac` (→ `~/homelab-iac`).
- **Operations**: `git add .` → `git diff --cached --quiet` (skip if clean) → `git commit -m <message>` → `git push` (15-second timeout).
- **Post-push hook**: automatically calls `sync_rag.run(reset=False)` to keep the RAG index in sync after every push.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

`sync_rag` keeps a **Qdrant** vector database on `orin-nano` (port **8002**) up to date with the latest content from two canonical Git repositories: `homelab-iac` and `lab-runner`. It is designed to be **incremental**—only changed files are re-indexed.

### How It Works

| Step | Detail |
|------|--------|
| **File collection** | Recursively scans both repos for `.md`, `.yaml`, `.yml`, `.py` files. Skips `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`, and specific files like `inventory.json` and `static/sw.js`. |
| **Hash comparison** | Computes a SHA-256 digest (first 16 hex chars) of each file's text content. Compares against a local cache at `~/.cache/raphael_rag_hashes.json`. |
| **Batch upsert** | Changed (or all, if `reset=True`) documents are sent in batches of **15** to `http://{ORIN_NANO_HOST}:8002/index` via POST. The first batch carries `reset: true` when a full rebuild is requested. |
| **Cache update** | After successful upsert, the new hash map is written back to the cache file. |
| **Return message** | Reports counts: changed files indexed, chunks upserted, unchanged files skipped. |

### Data Flow Diagram

```
lab-runner/*.py,*.md,*.yaml  ──┐
                               ├──► _collect_repo_docs() ──► SHA-256 diff
homelab-iac/*.py,*.md,*.yaml ──┘         │
                                         ▼
                              ~/.cache/raphael_rag_hashes.json
                                         │
                              changed docs only (batch=15)
                                         │
                                         ▼
                         POST http://orin-nano:8002/index
                              (Qdrant upsert endpoint)
```

### Integration Points

- **Triggered by `git_sync`**: every successful `git push` automatically invokes `sync_rag.run(reset=False)`.
- **Wiki planner watches**: `_wiki_planner.py` lists `sync_rag.py` and `git_sync.py` in its watched files, meaning changes to these tools trigger wiki regeneration.
- **Network dependency**: requires `ORIN_NANO_HOST` from `config.py` and a running Qdrant instance on port 8002.

---

## Summary Table

| Component | File | Key Port/Endpoint | Trigger |
|-----------|------|-------------------|---------|
| Tier Triage | `router_triage.py` | `ROUTER_URL/chat/completions` (LLM fallback) | Every incoming prompt |
| Git Sync | `tools/git_sync.py` | Git remote (push) | User/tool request |
| RAG Sync | `tools/sync_rag.py` | `orin-nano:8002/index` (Qdrant) | After git push, or manual invocation |
| Wiki Planner | `tools/_wiki_planner.py` | — | Periodic review / file watch |

This pipeline ensures that every prompt is intelligently routed, every action is grounded in current knowledge, and the knowledge base itself stays synchronised with the source of truth in Git.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:23 PM EST.*
