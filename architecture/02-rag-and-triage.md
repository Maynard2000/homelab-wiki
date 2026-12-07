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
- **Network**: communicates with the local LLM inference endpoint via standard `urllib.request` POST calls

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request is handed to the appropriate model along with a set of callable tools. The tool loop allows the model to invoke Python functions (tools) during a conversation—each tool returns a string result that is fed back into the context.

### Key Tools in the Pipeline

| Tool | Module | Purpose |
|------|--------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, and push changes in allowed repos |
| `_wiki_context` | `tools/_wiki_context.py` | Extract tool catalog and triage logic for wiki generation |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan wiki page generation with file watching and RAG queries |

### Tool Registration Pattern

Each tool module exports two constants:

```python
TOOL_NAME = "sync_rag"
TOOL_DESC = "Rebuild or incrementally update the Qdrant RAG index..."
```

And a `run(**kwargs) -> str` function that the loop calls. The tool's return string is injected back into the model's context as the tool result.

### `git_sync` — Git Operations

The `git_sync` tool restricts operations to two allowed repositories:

| Repo Key | Local Path |
|----------|-----------|
| `raphael` | `~/lab-runner` |
| `homelab-iac` | `~/homelab-iac` |

Execution flow: `git add .` → check `git diff --cached --quiet` → `git commit -m <message>` → `git push` (15s timeout) → **triggers `sync_rag` automatically** to keep the RAG index fresh after every push.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps a **Qdrant** vector database on `orin-nano` up to date with the latest content from both canonical repositories. It uses SHA-256 hashing to detect changed files and only re-indexes what actually changed.

### How It Works

1. **Document collection** — Recursively scans `~/homelab-iac` and `~/lab-runner` for files with extensions `.md`, `.yaml`, `.yml`, `.py`. Skips directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Also skips `inventory.json` and `static/sw.js`.

2. **Hash comparison** — Each file's content is hashed (SHA-256, first 16 hex chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. If a file's hash matches the cached value, it is skipped.

3. **Batch upsert** — Changed documents are sent in batches of **15** to the Qdrant indexing endpoint at `http://{ORIN_NANO_HOST}:8002/index` via POST with a 30-second timeout. The payload format is `{"docs": [...], "reset": bool}`.

4. **Cache update** — After successful indexing, the new hash map is written to disk for the next incremental run.

### Data Flow Diagram

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  ~/homelab-iac  │     │  hash comparison │     │  Qdrant on      │
│  ~/lab-runner   │────▶│  ~/.cache/       │────▶│  orin-nano:8002 │
│  (.md/.yaml/.py)│     │  raphael_rag_    │     │  /index endpoint │
└─────────────────┘     │  hashes.json     │     └─────────────────┘
                        └──────────────────┘
```

### Deployment Details

| Attribute | Value |
|-----------|-------|
| Target host | `ORIN_NANO_HOST` (from `config.py`) |
| Index port | **8002** |
| Batch size | 15 documents per request |
| Timeout | 30 seconds per batch |
| Cache path | `~/.cache/raphael_rag_hashes.json` |
| Trigger | Called by `git_sync` after every push, or manually via tool invocation |

---

## 4. Wiki Planner & Watch Integration

The `_wiki_planner.py` module defines wiki generation tasks that watch specific files for changes. For example, the triage/RAG wiki page watches:

- `router_triage.py`
- `web.py`
- `sync_rag.py`
- `git_sync.py`

When any watched file changes, the planner triggers a RAG query against the index and regenerates the relevant wiki page using the latest source files as context.

---

## 5. End-to-End Request Flow

```
User Prompt
    │
    ▼
classify_tier() ──▶ CHAT / CODE / STRATEGY
    │
    ▼
Route to tier model (3B / 14B / 32B)
    │
    ▼
Model may invoke tools (sync_rag, git_sync, etc.)
    │
    ▼
Tool results fed back into context
    │
    ▼
Final response delivered to user
```

The `git_sync` tool closes the loop: after committing changes, it calls `sync_rag`, which updates the Qdrant index, ensuring the next RAG-augmented prompt has access to the freshest knowledge.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:30 PM EST.*
