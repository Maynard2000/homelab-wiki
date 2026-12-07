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
- **Network**: communicates with the local LLM inference endpoint via standard HTTP POST

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request is handed to the appropriate model tier, which can invoke **tools**—Python functions registered with a `TOOL_NAME` and `TOOL_DESC`. The tool loop executes them and returns results to the user.

### Key Tools in the Pipeline

| Tool | File | Purpose |
|------|------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, and push changes in allowed repos |
| `_wiki_context` | `tools/_wiki_context.py` | Generate wiki page context from source files |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan and orchestrate wiki page generation |

### Tool Registration Pattern

Each tool module exports two constants and a `run()` function:

```python
TOOL_NAME = "sync_rag"
TOOL_DESC = "Rebuild or incrementally update the Qdrant RAG index..."

def run(reset: bool = False, **kwargs) -> str:
    ...
```

The tool loop discovers these modules, presents their descriptions to the model, and calls `run()` with parsed arguments when the model requests execution.

### `git_sync` — Git Operations Tool

The `git_sync` tool stages, commits, and pushes changes in two allowed repositories:

| Repo Key | Local Path |
|----------|-----------|
| `raphael` | `~/lab-runner` |
| `homelab-iac` | `~/homelab-iac` |

**Execution flow:**

1. Validates the repo name against `ALLOWED_REPOS`
2. Runs `git add .` in the target directory
3. Checks `git diff --cached --quiet` — if no staged changes, returns early
4. Commits with the provided message (default: "Update via Raphael")
5. Pushes with a 15-second timeout
6. **Automatically triggers `sync_rag_run(reset=False)`** to keep the RAG index in sync after every push

This last step is critical: every git push immediately cascades into a RAG re-index, ensuring the knowledge base never drifts from the canonical source.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps a **Qdrant vector database** (hosted on `orin-nano` at port **8002**) up to date with the latest content from two source repositories. It uses SHA-256 hashing to detect changes and only re-indexes files that have actually changed.

### Data Sources

| Source Name | Directory | Allowed Extensions |
|------------|-----------|-------------------|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |

**Excluded paths**: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`, plus specific files like `inventory.json` and `static/sw.js`.

### Incremental Sync Logic

```
┌─────────────────────────────────────────────────────┐
│  1. Collect all eligible docs from both repos       │
│  2. Load previous hash cache (~/.cache/            │
│     raphael_rag_hashes.json)                       │
│  3. SHA-256 hash each file's text (first 16 chars) │
│  4. Compare against cached hashes                  │
│  5. Only changed/new files → to_index list         │
│  6. POST batches of 15 docs to Qdrant /index       │
│  7. Update hash cache on success                   │
└─────────────────────────────────────────────────────┘
```

### Key Parameters

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `RAG_INDEX_URL` | `http://{ORIN_NANO_HOST}:8002/index` | Qdrant indexing endpoint |
| `HASH_CACHE` | `~/.cache/raphael_rag_hashes.json` | Persistent hash state |
| `batch_size` | 15 documents | Upsert batch size per HTTP request |
| `timeout` | 30 seconds | Per-batch request timeout |
| `reset` flag | Boolean | If `True`, clears the collection before first batch |

### Document Payload Structure

Each document sent to Qdrant contains:

```json
{
  "source": "homelab-iac",
  "path": "playbooks/deploy.yml",
  "text": "<full file content>"
}
```

The Qdrant service at port 8002 handles chunking and embedding internally, returning the count of upserted chunks.

---

## 4. How It All Wires Together

### End-to-End Data Flow

```
User Prompt
    │
    ▼
classify_tier() ──► CHAT / CODE / STRATEGY
    │
    ▼
Model Tier (3B / 14B / 32B)
    │
    ├──► Tool invocation (sync_rag, git_sync, etc.)
    │         │
    │         ▼
    │    git_sync pushes ──► auto-triggers sync_rag
    │         │
    │         ▼
    │    sync_rag hashes files ──► POST to Qdrant:8002
    │         │
    │         ▼
    │    Hash cache updated (~/.cache/raphael_rag_hashes.json)
    │
    ▼
Response to User
```

### Service Dependencies

| Component | Host | Port | Role |
|-----------|------|------|------|
| `raphael-router.service` | Local | 8085 | LLM inference + triage endpoint |
| Qdrant RAG | `orin-nano` | 8002 | Vector storage & retrieval |
| Git remotes | GitHub | 443 | Canonical source of truth |

### Wiki Planner Integration

The `_wiki_planner.py` tool watches key files (`router_triage.py`, `web.py`, `sync_rag.py`, `git_sync.py`) and triggers wiki page regeneration when they change. It uses RAG queries against the Qdrant index to pull relevant context for each wiki section, ensuring documentation stays grounded in actual code.

---

## Summary

The three subsystems form a closed loop: triage routes requests, tools execute actions, and the RAG pipeline keeps knowledge current. The critical coupling point is `git_sync` → `sync_rag`, which guarantees that every committed change is immediately reflected in the vector index—no manual intervention required.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 00:09 UTC.*
