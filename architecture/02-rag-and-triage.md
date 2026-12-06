# Triage, Tool Loop & Incremental RAG Pipeline

## Overview

This page documents the three interconnected subsystems that form the backbone of Raphael's request-handling architecture: the **tier triage classifier**, the **tool execution loop**, and the **incremental RAG indexing pipeline**. Together they ensure every user prompt is routed to the right model tier, executed with the appropriate tools, and kept in sync with the latest knowledge base.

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

- **Service**: `raphael-router.service` on port **8085** (defined in `profile_infra.yaml`)
- **Host**: Orin Nano (memory-rag-host)
- **Config dependency**: Imports `ROUTER_URL` from `config.py`

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request is handed to the appropriate model which may invoke **tools**—Python functions with a standard `run()` signature. The tool loop orchestrates execution, captures output, and feeds results back to the model for multi-step reasoning.

### Key Tools in the Pipeline

| Tool | File | Purpose |
|------|------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, and push changes in allowed repos |
| `_wiki_context` | `tools/_wiki_context.py` | Generate wiki page context from source files |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan incremental wiki page generation with RAG queries |

### Tool Registration Pattern

Each tool module exports two constants and a `run()` function:

```python
TOOL_NAME = "sync_rag"
TOOL_DESC = "Rebuild or incrementally update the Qdrant RAG index..."

def run(reset: bool = False, **kwargs) -> str:
    ...
```

The `_wiki_planner.py` module references tools by their file paths under `RUNNER_DIR / "tools/"`, maintaining a watch list for change detection (e.g., `["router_triage.py", "web.py", "sync_rag.py", "git_sync.py"]`).

### Git Sync Tool Details

The `git_sync` tool operates on exactly two allowed repositories:

| Repo Key | Local Path |
|----------|-----------|
| `raphael` | `~/lab-runner` |
| `homelab-iac` | `~/homelab-iac` |

Execution flow: `git add .` → check staged diff → `git commit -m <message>` → `git push` (15s timeout) → **triggers `sync_rag` automatically** after successful push. This ensures the RAG index is always current after any code change lands.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps a **Qdrant vector database** on the Orin Nano up to date with the latest content from both canonical repositories. It uses SHA-256 hashing to detect changed files and only re-indexes what's new—making it fast enough to run after every git push.

### How It Works (Step by Step)

1. **Collect documents** — Recursively scans `~/homelab-iac` and `~/lab-runner` for files with extensions `.md`, `.yaml`, `.yml`, `.py`. Skips directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Also skips specific files: `inventory.json`, `static/sw.js`.

2. **Hash comparison** — Each file's text content is hashed with SHA-256 (first 16 hex chars). Previous hashes are cached at `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or all files on `reset=True`) are queued for indexing.

3. **Batch upload** — Changed documents are sent in batches of **15** to the Qdrant indexing endpoint at `http://{ORIN_NANO_HOST}:8002/index` via HTTP POST with a 30-second timeout. The payload format is:

```json
{"docs": [{"source": "homelab-iac", "path": "relative/path.md", "text": "..."}], "reset": false}
```

4. **Persist hash cache** — After successful upload, the new hash map is written to disk so subsequent runs can skip unchanged files.

### Data Flow Diagram

```
┌─────────────────┐     git push      ┌──────────────┐
│  lab-runner /   │ ────────────────► │  Remote Git  │
│  homelab-iac    │                   └──────────────┘
└────────┬────────┘
         │ git_sync triggers sync_rag
         ▼
┌─────────────────┐   SHA-256 diff    ┌──────────────────────────┐
│  sync_rag.py    │ ────────────────► │ ~/.cache/raphael_rag_    │
│                 │                   │ hashes.json              │
└────────┬────────┘                   └──────────────────────────┘
         │ changed docs (batch=15)
         ▼
┌─────────────────┐   HTTP POST       ┌──────────────────────────┐
│  Orin Nano      │ ◄──────────────── │  Qdrant :8002/index      │
│  (vector DB)    │                   │  (embedding + storage)   │
└─────────────────┘                   └──────────────────────────┘
```

### Key Configuration Values

| Parameter | Value | Source |
|-----------|-------|--------|
| Index endpoint | `http://{ORIN_NANO_HOST}:8002/index` | `config.py` → `ORIN_NANO_HOST` |
| Hash cache path | `~/.cache/raphael_rag_hashes.json` | Hardcoded in `sync_rag.py` |
| Batch size | 15 documents | Hardcoded |
| Upload timeout | 30 seconds | Hardcoded |
| Allowed extensions | `.md`, `.yaml`, `.yml`, `.py` | `ALLOWED_EXTS` set |

---

## How It All Wires Together

1. **User prompt arrives** → `classify_tier()` in `router_triage.py` assigns a tier via keyword/length/LLM cascade.
2. **Tier routes to model** → CHAT goes to 3B, CODE to 14B/Tactician, STRATEGY to 32B/35B/Strategist.
3. **Model invokes tools** → If the response requires action (git commit, RAG sync, wiki generation), the tool loop calls the appropriate `run()` function.
4. **`git_sync` auto-triggers `sync_rag`** → After any successful push, the RAG index is incrementally updated so the next query sees fresh knowledge.
5. **Wiki planner watches source files** → `_wiki_planner.py` monitors `router_triage.py`, `web.py`, `sync_rag.py`, and `git_sync.py` for changes, triggering incremental wiki page regeneration via RAG queries against the Qdrant index.

This creates a closed loop: code changes → git push → RAG re-index → wiki regeneration → improved context for future prompts.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:56 UTC.*
