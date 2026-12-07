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
7. **Final default** — If the LLM call fails or returns nothing parseable, the function falls back to a final strategy-keyword check; if none match, it defaults to **CODE**.

### Key Implementation Details

- **No external dependencies** — uses only `urllib.request` and `json` from the standard library.
- **System prompt** is a compact instruction telling the model to reply with exactly one word.
- **Config dependency** — imports `ROUTER_URL` from `config.py`, which points to the local LLM router's base URL.

---

## 2. Incremental RAG Sync (`sync_rag.py`)

### What It Does

`sync_rag.py` keeps the Qdrant vector database on **orin-nano** up to date with the latest content from two canonical Git repositories: `homelab-iac` and `lab-runner`. It is designed to be **incremental**—only changed files are re-indexed.

### How It Works

| Step | Detail |
|------|--------|
| **Source collection** | Recursively walks both repos for files with extensions `.md`, `.yaml`, `.yml`, `.py`. Skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Also skips `inventory.json` and `static/sw.js`. |
| **Hash comparison** | Each file's text is SHA-256 hashed (first 16 hex chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only files whose digest changed (or new files) are queued for indexing. |
| **Batched upsert** | Changed documents are sent in batches of 15 to `http://{ORIN_NANO_HOST}:8002/index` via HTTP POST. The first batch carries `reset: true` if a full rebuild was requested. |
| **Cache update** | After successful sync, the new hash map is written to disk so the next run can diff against it. |
| **Reset mode** | Passing `reset=True` forces re-indexing of all files regardless of hash state. |

### Return Values

- **No changes**: `"RAG up-to-date: 0 changed files (N checked)."`
- **Success**: `"RAG sync complete: updated X changed doc(s) (Y chunks; Z unchanged)."`
- **Failure**: `"RAG sync failed: <exception>"`

---

## 3. Git Sync & RAG Coupling (`git_sync.py`)

### What It Does

`git_sync.py` is a tool that stages, commits, and pushes changes in one of two allowed repositories (`lab-runner` or `homelab-iac`). Critically, **after a successful push it automatically triggers `sync_rag.run(reset=False)`**, ensuring the vector index stays in lockstep with the remote.

### Data Flow

```
User prompt → classify_tier() → model tier selected
                                      ↓
                              tool execution (e.g., git_sync)
                                      ↓
                         git add → commit → push
                                      ↓
                         sync_rag.run(reset=False)
                                      ↓
                    hash diff → batch upsert to orin-nano:8002
```

### Allowed Repositories

| Key | Local Path |
|-----|-----------|
| `raphael` | `~/lab-runner` |
| `homelab-iac` | `~/homelab-iac` |

The tool validates that the target directory contains a `.git` folder before proceeding. It uses `subprocess.run` with `check=True` for each git command and a 15-second timeout on push.

---

## 4. Wiki Planner Integration (`_wiki_planner.py`)

The wiki planner references `router_triage.py` and `sync_rag.py` as watched files. When either changes, the planner re-generates relevant wiki pages. The planner also defines structured page specs (slug, title, RAG query, source files, watch list) that drive automated documentation updates—ensuring the wiki stays synchronized with code changes.

---

## 5. Wiring Summary

| Component | Port / Endpoint | Trigger |
|-----------|----------------|---------|
| Triage classifier | `ROUTER_URL/chat/completions` (LLM fallback only) | Every incoming prompt |
| RAG index service | `orin-nano:8002/index` | `sync_rag.run()` or `git_sync` post-push |
| Hash cache | `~/.cache/raphael_rag_hashes.json` | Read/written by `sync_rag.py` |
| Git repos | `~/lab-runner`, `~/homelab-iac` | `git_sync.py` tool invocation |

The architecture is intentionally lightweight: no message queues, no daemons beyond the Qdrant index service on orin-nano. All coordination happens through direct function calls and HTTP requests, keeping the system auditable and easy to debug.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:35 PM EST.*
