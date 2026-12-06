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

- **Service**: `raphael-router.service` on port **8085** (defined in `profile_infra.yaml`)
- **Host**: Orin Nano (memory-rag-host)
- **Config dependency**: `ROUTER_URL` is imported from `config.py`

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request is handed to the appropriate model along with a set of callable tools. The tool loop allows models to invoke Python functions (tools) to gather live system data, execute commands, or manage infrastructure—then feed results back into the conversation.

### Key Tools in the Loop

| Tool | Module | Purpose |
|------|--------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, and push changes in allowed repos |
| `_wiki_context` | `tools/_wiki_context.py` | Extract tool catalogs and triage logic for wiki generation |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan and orchestrate wiki page generation with RAG queries |

### How `git_sync` Works

The `git_sync` tool accepts a `repo` argument (either `"raphael"` or `"homelab-iac"`) and a `message` string. It:

1. Validates the repo exists and has a `.git` directory
2. Runs `git add .` in the target directory
3. Checks `git diff --cached --quiet` — if no staged changes, returns early
4. Commits with the provided message
5. Pushes to remote (15-second timeout)
6. **Automatically triggers `sync_rag_run(reset=False)`** to keep the RAG index in sync after every push

This last step is critical: every git push cascades into a RAG re-index, ensuring the knowledge base never drifts from the canonical source.

### How `_wiki_planner` Orchestrates

The wiki planner defines page-generation tasks as structured dictionaries. Each task specifies:

- A **slug** (output path), **title**, and **rag_query** for retrieval
- A list of **files** to read directly (e.g., `router_triage.py`, `sync_rag.py`, `git_sync.py`)
- A **watch** list of files/directories that trigger regeneration when changed
- Optional **extra_context** injected alongside RAG results

This means wiki pages are regenerated reactively when source files change, keeping documentation in lockstep with code.

---

## 3. Incremental RAG Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps a Qdrant vector database on Orin Nano up to date with the latest content from two canonical repositories: `homelab-iac` and `lab-runner`. It uses SHA-256 hashing to detect changed files and only re-indexes what's new or modified.

### Data Flow

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  homelab-iac/   │     │                  │     │  Qdrant on      │
│  lab-runner/    │────▶│  sync_rag.py     │────▶│  orin-nano:8002 │
└─────────────────┘     │  (hash diff)     │     └─────────────────┘
                        └──────────────────┘
                                │
                                ▼
                        ~/.cache/raphael_rag_hashes.json
```

### Configuration & Constraints

| Parameter | Value |
|-----------|-------|
| Index endpoint | `http://{ORIN_NANO_HOST}:8002/index` |
| Hash cache | `~/.cache/raphael_rag_hashes.json` |
| Allowed extensions | `.md`, `.yaml`, `.yml`, `.py` |
| Skipped directories | `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage` |
| Skipped files | `inventory.json`, `static/sw.js` |
| Batch size | 15 documents per HTTP request |
| Request timeout | 30 seconds |

### Incremental Logic

1. **Collect** — Walk both repos recursively, filtering by extension and skip-list. Each file becomes a document with `source`, `path`, and `text` fields.
2. **Hash** — Compute a SHA-256 digest (first 16 hex chars) of each document's text. Compare against the cached hash file.
3. **Diff** — Only documents whose hash differs (or all, if `reset=True`) are queued for indexing.
4. **Upsert** — Send batches of 15 to the Qdrant index endpoint via POST. The first batch includes `reset: true` if a full rebuild was requested.
5. **Persist** — Write the new hash map to `~/.cache/raphael_rag_hashes.json` so the next run can diff again.

### Trigger Points

The RAG sync is invoked in two scenarios:

- **After `git_sync`** — automatically, with `reset=False` (incremental only)
- **Manual invocation** — via the tool loop when a user says "sync rag" or "rebuild index"

---

## How It All Wires Together

```
User Prompt
    │
    ▼
classify_tier()  ──▶  CHAT / CODE / STRATEGY
    │
    ▼
Model (tier-appropriate) + Tool Loop
    │
    ├──▶ git_sync ──▶ git push ──▶ sync_rag ──▶ Qdrant:8002
    │
    └──▶ Other tools (hardware scan, service restart, etc.)
```

The entire pipeline is designed for **low latency and eventual consistency**: triage adds ≤ 2.5 seconds, tool execution is synchronous, and RAG sync runs incrementally after every push so the next query always hits fresh data.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:25 UTC.*
