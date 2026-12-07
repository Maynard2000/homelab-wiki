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
- **Config dependency**: `ROUTER_URL` imported from `config.py`
- **No external dependencies**: uses only `urllib.request` and `json` from the standard library

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request is handed to the appropriate model, which may invoke **tools**—Python functions registered in `lab-runner/tools/`. Each tool module exports a `TOOL_NAME`, `TOOL_DESC`, and a `run()` function. The tool loop parses the model's output for tool calls, executes them, and feeds results back.

### Key Tools in the Pipeline

| Tool | Module | Purpose |
|------|--------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, and push changes in allowed repos |
| `_wiki_context` | `tools/_wiki_context.py` | Generate wiki page context from source files |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan incremental wiki page updates |

### Tool Chaining

The `git_sync` tool demonstrates internal chaining: after a successful `git push`, it calls `sync_rag_run(reset=False)` to immediately re-index any changed files. This ensures the RAG knowledge base stays current without a separate manual step.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps the **Qdrant vector database** on `orin-nano` (port **8002**) up to date with the latest content from two canonical Git repositories: `homelab-iac` and `lab-runner`.

### How Incremental Sync Works

1. **File collection** — `_collect_repo_docs()` walks both repos recursively, filtering to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`) and skipping directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. It also excludes `inventory.json` and `static/sw.js`.
2. **Hash comparison** — Each file's content is SHA-256 hashed (first 16 hex chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`. Only files whose hash differs from the cache (or all files on `reset=True`) are queued for re-indexing.
3. **Batched upsert** — Changed documents are sent in batches of **15** to `http://{ORIN_NANO_HOST}:8002/index` via POST. The first batch carries `reset: true` if a full rebuild was requested; subsequent batches use `reset: false`.
4. **Cache update** — After successful upsert, the new hash map is written to disk.

### Data Flow

```
homelab-iac/ ──┐
               ├── _collect_repo_docs() ──► SHA-256 diff ──► batch POST ──► Qdrant (orin-nano:8002)
lab-runner/  ──┘                                                          ▲
                                                                          │
                                                          ~/.cache/raphael_rag_hashes.json
```

### Deployment Details

| Parameter | Value |
|-----------|-------|
| Index endpoint | `http://{ORIN_NANO_HOST}:8002/index` |
| Batch size | 15 documents per request |
| Timeout | 30 seconds per batch |
| Hash cache path | `~/.cache/raphael_rag_hashes.json` |
| Allowed extensions | `.md`, `.yaml`, `.yml`, `.py` |
| Triggered by | Manual call, `git_sync` tool, or wiki planner |

---

## 4. Wiki Planner & Incremental Page Updates (`_wiki_planner.py`)

The wiki planner defines a set of **page specs**, each with a slug, title, RAG query, source files, and a `watch` list. When a watched file changes (e.g., `router_triage.py`, `web.py`, `sync_rag.py`, `git_sync.py`), the planner triggers a targeted RAG query and regenerates only the affected wiki page. This avoids full wiki rebuilds and keeps documentation synchronized with code changes.

---

## 5. End-to-End Request Flow

```
User Prompt
    │
    ▼
classify_tier()  ──► CHAT / CODE / STRATEGY
    │
    ▼
Route to model (3B / 14B / 32B)
    │
    ▼
Model invokes tools (sync_rag, git_sync, etc.)
    │
    ▼
git_sync ──► git push ──► sync_rag ──► Qdrant re-index
    │
    ▼
Wiki planner detects changed files ──► incremental page update
```

Every layer is designed for **minimal latency and maximum freshness**: triage adds ≤ 2.5 s, RAG sync only touches changed files, and wiki pages regenerate only when their watched sources change.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:10 PM EST.*
