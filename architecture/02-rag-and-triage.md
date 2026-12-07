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
7. **Final default** — If the LLM call fails or returns nothing useful, the function falls back to a second check of strategy triggers; if none match, it defaults to **CODE**.

### Key Implementation Details

- **No external dependencies** — uses only `json`, `urllib.request`, and the `ROUTER_URL` from `config.py`.
- **System prompt** — a concise instruction (`TRIAGE_SYSTEM`) tells the 3B model to reply with exactly one word.
- **Fail-safe** — the entire LLM call is wrapped in a `try/except` that silently passes on any error, ensuring the classifier never blocks a request.

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request is handed to the appropriate model, which may invoke **tools** to perform real actions on the homelab. The tool loop is the bridge between LLM reasoning and infrastructure execution.

### Tool Registry & Wiki Planner

The `_wiki_planner.py` module defines a structured catalog of wiki-generation tasks. Each entry specifies:

| Field | Purpose |
|-------|---------|
| `slug` | Output page path (e.g., `tools/03-tool-registry.md`) |
| `title` | Human-readable page title |
| `rag_query` | Semantic search query to pull relevant context from Qdrant |
| `files` | Canonical source files to include verbatim |
| `watch` | File/directory globs that trigger regeneration on change |
| `extra_context` | Dynamically generated context (e.g., full tool table, triage source code) |

This planner watches key files (`router_triage.py`, `web.py`, `sync_rag.py`, `git_sync.py`, `tools/`) and regenerates wiki pages when they change, keeping documentation in lockstep with code.

### Tool Context (`_wiki_context.py`)

The `_wiki_context.py` module assembles context blocks for wiki generation. It pulls in the extracted tool catalog and the full source of `router_triage.py`, then feeds them alongside RAG query results into the generation prompt. This ensures generated pages are grounded in actual source code, not hallucinated.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps a **Qdrant** vector database on `orin-nano` (port **8002**) up to date with the latest content from two canonical Git repositories: `homelab-iac` and `lab-runner`. It is designed to be **incremental**—only changed files are re-indexed.

### How It Works

| Step | Detail |
|------|--------|
| **Source collection** | Recursively walks both repos, collecting files with extensions `.md`, `.yaml`, `.yml`, `.py`. Skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Also skips `inventory.json` and `static/sw.js`. |
| **Hash comparison** | Each file's text is SHA-256 hashed (first 16 hex chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only files whose hash differs from the cache are queued for indexing. |
| **Batch upsert** | Changed docs are sent in batches of **15** to `http://{ORIN_NANO_HOST}:8002/index` via HTTP POST. The first batch includes a `reset: true` flag if a full rebuild is requested. |
| **Cache update** | After successful indexing, the hash cache is written back to disk. |
| **Reset mode** | Passing `reset=True` forces a full re-index regardless of hash state. |

### Return Messages

- **No changes:** `"RAG up-to-date: 0 changed files (N checked)."`
- **Success:** `"RAG sync complete: updated X changed doc(s) (Y chunks; Z unchanged)."`
- **Failure:** `"RAG sync failed: <exception>"`

---

## 4. Git Sync & RAG Coupling (`git_sync.py`)

### What It Does

The `git_sync` tool stages, commits, and pushes changes in one of two allowed repos (`lab-runner` or `homelab-iac`). Critically, **it automatically triggers an incremental RAG sync** after a successful push.

### Data Flow

```
User prompt → classify_tier() → model tier
                                    ↓
                              tool invocation (e.g., git_sync)
                                    ↓
                         git add → commit → push
                                    ↓
                         sync_rag.run(reset=False)
                                    ↓
                    Qdrant on orin-nano:8002 updated
```

### Allowed Repos

| Key | Path |
|-----|------|
| `raphael` | `~/lab-runner` |
| `homelab-iac` | `~/homelab-iac` |

The tool validates that the target directory exists and contains a `.git` folder before proceeding. It uses `subprocess.run` with `check=True` for each git command, and a 15-second timeout on push.

---

## 5. Wiring Summary

| Component | File | Network / Port | Key Dependency |
|-----------|------|---------------|----------------|
| Triage classifier | `router_triage.py` | `ROUTER_URL` (OpenAI-compat) | `config.py` |
| RAG indexer | `sync_rag.py` | `orin-nano:8002` | `config.py` (`ORIN_NANO_HOST`) |
| Git sync | `git_sync.py` | Git remote | `sync_rag.py` (imported) |
| Wiki planner | `_wiki_planner.py` | — | Watches source files for changes |
| Wiki context | `_wiki_context.py` | — | Tool catalog + triage source |

The architecture is deliberately minimal: no message queues, no databases beyond Qdrant, no external orchestrators. Each component is a plain Python module with a `run()` function, wired together by direct imports and HTTP calls. The incremental hash cache ensures RAG sync is fast enough to run inline after every git push, keeping the knowledge base fresh without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:11 AM EST.*
