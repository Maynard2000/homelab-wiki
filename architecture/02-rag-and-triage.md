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

- **Service**: `raphael-router.service` on port **8085** (defined in the lab-runner stack)
- **Config dependency**: `ROUTER_URL` imported from `config.py`
- **No external dependencies**: uses only `urllib.request` and `json` from the standard library

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request enters the tool loop. Tools are Python modules under `lab-runner/tools/` that expose a `run()` function. The loop selects, invokes, and returns results from the appropriate tool based on the classified tier and the user's intent.

### Key Tools in the Pipeline

| Tool | File | Purpose |
|------|------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, push changes in allowed repos, then trigger RAG sync |
| `_wiki_context` | `tools/_wiki_context.py` | Generate wiki page context from source files and triage logic |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan incremental wiki page generation with file watchers |

### Tool Interface Contract

Every tool module defines:

- `TOOL_NAME` — unique string identifier
- `TOOL_DESC` — human-readable description for the LLM's function-calling schema
- `run(**kwargs) -> str` — the entry point, always returning a string result

### `git_sync` — Commit & Push with RAG Cascade

The `git_sync` tool is notable because it chains into `sync_rag` automatically:

1. Validates the target repo against `ALLOWED_REPOS` (only `raphael` → `~/lab-runner` and `homelab-iac` → `~/homelab-iac`)
2. Runs `git add .`, checks for staged changes via `git diff --cached --quiet`
3. Commits with the provided message, pushes with a 15-second timeout
4. **Automatically calls `sync_rag_run(reset=False)`** to update the vector index with any changed files

This means every git push immediately propagates to the RAG knowledge base—no manual reindex step needed.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps a Qdrant vector database on `orin-nano` up to date with the latest content from two canonical Git repositories: **homelab-iac** and **lab-runner**. It uses content hashing to skip unchanged files, making periodic syncs fast and cheap.

### How It Works

| Step | Detail |
|------|--------|
| **Source collection** | Recursively scans `~/homelab-iac` and `~/lab-runner` for files with extensions `.md`, `.yaml`, `.yml`, `.py` |
| **Exclusions** | Skips `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`, plus specific files like `inventory.json` and `static/sw.js` |
| **Hash cache** | Stores SHA-256 digests (first 16 hex chars) in `~/.cache/raphael_rag_hashes.json` |
| **Change detection** | Compares current file hashes against cached hashes; only changed or new files are queued |
| **Batch upload** | Sends changed docs in batches of 15 to `http://{ORIN_NANO_HOST}:8002/index` via POST |
| **Reset mode** | When `reset=True`, the first batch includes `"reset": true` to wipe the existing index before re-uploading |
| **Cache update** | After successful upload, writes the new hash map to disk |

### Data Flow

```
┌─────────────────┐       ┌──────────────────┐       ┌─────────────────┐
│  Git Repos      │       │  sync_rag.py     │       │  Qdrant on      │
│  ~/lab-runner   │──────▶│  hash & diff     │──────▶│  orin-nano:8002 │
│  ~/homelab-iac  │       │  batch upload    │       │  vector index   │
└─────────────────┘       └──────────────────┘       └─────────────────┘
        │                          │
        │   git_sync triggers     │   hash cache
        │   sync_rag automatically│   ~/.cache/raphael_rag_hashes.json
        ▼                          ▼
```

### Deployment Details

- **Target**: Qdrant instance on `orin-nano` at port **8002**
- **Endpoint**: `POST /index` with JSON body `{"docs": [...], "reset": bool}`
- **Timeout**: 30 seconds per batch
- **Trigger**: Called manually or automatically after `git_sync` completes a push
- **Idempotent**: Running with no changes returns "RAG up-to-date: 0 changed files"

---

## 4. Wiki Planner & Context Generation

### What It Does

The `_wiki_planner.py` module defines a set of wiki page generation tasks. Each task specifies:

- A **slug** (output page path)
- A **RAG query** to retrieve relevant context
- **Source files** to read directly
- **Watch paths** for incremental regeneration

This enables automated wiki maintenance: when watched files change, the corresponding wiki pages are regenerated using both direct file reads and RAG-retrieved context.

### Example Task Structure

| Slug | RAG Query | Watches |
|------|-----------|---------|
| `tools/03-tool-registry.md` | "Raphael tools registry capabilities SSH Ansible Docker wiki" | `tools/` |
| `runbooks/04-operations-and-roadmap.md` | "runbook service bringup scout surgeon future projects roadmap" | `docs/` |

---

## 5. How It All Wires Together

1. **User prompt arrives** → `classify_tier()` in `router_triage.py` assigns CHAT/CODE/STRATEGY
2. **Tier routes to model** → the appropriate LLM tier handles the request
3. **Tool invocation** → if the model calls a tool (e.g., `git_sync`, `sync_rag`), the tool loop executes it
4. **RAG stays fresh** → `git_sync` auto-triggers `sync_rag`, which hashes and uploads changed files to Qdrant
5. **Wiki stays current** → `_wiki_planner` detects file changes in watch paths and regenerates documentation pages using both direct reads and RAG context

The entire pipeline is designed for **zero manual intervention**: push code, and the knowledge base, wiki, and vector index update automatically.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:13 UTC.*
