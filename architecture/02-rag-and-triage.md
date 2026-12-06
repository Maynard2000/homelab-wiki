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
- **Config dependency**: `ROUTER_URL` imported from `config.py`

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request is handled by the appropriate model, which may invoke **tools** to perform real actions on the homelab. The tool loop is the mechanism by which Raphael doesn't just *talk*—it *acts*.

### Key Tools in the Loop

| Tool | Module | Purpose |
|------|--------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, and push changes in allowed repos |
| `_wiki_context` | `tools/_wiki_context.py` | Extract tool catalog and triage logic for wiki generation |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan wiki page generation with RAG queries and file watches |

### Tool Registration Pattern

Each tool module exposes two module-level constants:

```python
TOOL_NAME = "sync_rag"
TOOL_DESC = "Rebuild or incrementally update the Qdrant RAG index..."
```

And a `run()` function that accepts keyword arguments and returns a string result. This uniform interface lets the tool loop dispatch any registered tool by name.

### `git_sync` — Git Operations Tool

The `git_sync` tool is restricted to two allowed repositories:

| Repo Key | Local Path |
|----------|-----------|
| `raphael` | `~/lab-runner` |
| `homelab-iac` | `~/homelab-iac` |

**Execution flow:**

1. Validates the repo name against `ALLOWED_REPOS` and confirms `.git` exists
2. Runs `git add .` in the target directory
3. Checks `git diff --cached --quiet` — if no staged changes, returns early
4. Commits with the provided message (default: "Update via Raphael")
5. Pushes with a 15-second timeout
6. **Automatically triggers `sync_rag_run(reset=False)`** to keep the RAG index in sync after every push

This last step is critical: every git push automatically cascades into a RAG re-index, ensuring the knowledge base never drifts from the canonical source.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps the **Qdrant vector database** on Orin Nano up to date with the latest content from two source repositories. It uses SHA-256 hashing to detect changes and only re-indexes files that have actually changed—making it fast and efficient.

### How It Works

**Source repositories scanned:**

| Source Name | Path |
|-------------|------|
| `homelab-iac` | `~/homelab-iac` |
| `lab-runner` | `~/lab-runner` |

**File filtering:**

- **Allowed extensions**: `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories**: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Skipped files**: `inventory.json`, `static/sw.js`

**Incremental logic:**

1. Collects all eligible documents from both repos
2. Computes a SHA-256 digest (first 16 hex chars) of each file's text content
3. Compares against a persistent hash cache at `~/.cache/raphael_rag_hashes.json`
4. Only files with changed digests (or all files if `reset=True`) are queued for indexing
5. Documents are sent in **batches of 15** to the Qdrant index endpoint
6. On success, the hash cache is updated with the new digests

### Network Wiring

| Component | Endpoint | Port |
|-----------|----------|------|
| Qdrant Index API | `http://{ORIN_NANO_HOST}:8002/index` | 8002 |
| Router (triage LLM) | `{ROUTER_URL}/chat/completions` | 8085 |

The `sync_rag` tool POSTs JSON payloads containing `{"docs": [...], "reset": bool}` to the Qdrant endpoint. Each doc carries `source`, `path`, and `text` fields. The response includes an `upserted` count.

### Data Flow Summary

```
User Prompt
    │
    ▼
classify_tier() ──► CHAT / CODE / STRATEGY
    │
    ▼
Model handles request (may invoke tools)
    │
    ├──► git_sync ──► git add/commit/push ──► sync_rag (auto-triggered)
    │                                              │
    │                                              ▼
    │                                    SHA-256 diff check
    │                                              │
    │                                              ▼
    │                                    POST batches to Qdrant :8002
    │                                              │
    │                                              ▼
    │                                    Hash cache updated
    │
    └──► Other tools (wiki, hardware scan, etc.)
```

---

## 4. Wiki Planner Integration (`_wiki_planner.py`)

The wiki planner defines structured page-generation specs that tie into the RAG pipeline. Each spec includes:

- **slug** — the output page path
- **rag_query** — semantic search query for context retrieval
- **files** — explicit source files to include
- **watch** — file patterns that trigger regeneration (e.g., `router_triage.py`, `web.py`, `sync_rag.py`, `git_sync.py`)

This means changes to core pipeline files automatically flag wiki pages for regeneration, keeping documentation in lockstep with code.

---

## 5. Deployment Summary

| Service | Host | Port | Role |
|---------|------|------|------|
| `raphael-router.service` | Orin Nano | 8085 | LLM inference + triage classification |
| Qdrant Index API | Orin Nano | 8002 | Vector storage + upsert endpoint |
| Hash cache | Local | — | `~/.cache/raphael_rag_hashes.json` |

The entire pipeline is designed for **zero-downtime incremental updates**: triage is keyword-first (no LLM latency for obvious cases), git sync auto-triggers RAG re-indexing, and the hash-based diff ensures only changed files are re-embedded.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:14 UTC.*
