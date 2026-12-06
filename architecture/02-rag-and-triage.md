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
- **Model served**: `qwen2.5-3b-instruct` — chosen for speed and low memory footprint so the triage call completes within the 2.5-second timeout budget.

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request enters the tool loop. Tools are Python modules under `lab-runner/tools/` that expose a `run()` function. The loop selects, invokes, and returns tool output to the user or feeds it back to the model for further reasoning.

### Key Tools (from canonical Git files)

| Tool | Module | Purpose |
|------|--------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index on Orin Nano |
| `git_sync` | `tools/git_sync.py` | Stage, commit, and push changes in allowed repos (`raphael` or `homelab-iac`) |
| `_wiki_context` | `tools/_wiki_context.py` | Extract tool catalogs and triage logic for wiki page generation |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan incremental wiki page updates by watching specific files |

### Tool Wiring

- **`git_sync`** calls `sync_rag.run(reset=False)` automatically after a successful push, ensuring the RAG index stays current with the latest committed state.
- **`_wiki_planner`** defines watch lists (e.g., `["router_triage.py", "web.py", "sync_rag.py", "git_sync.py"]`) so that changes to core files trigger wiki regeneration for affected pages.
- **Allowed repos** are hardcoded in `git_sync.py`: `raphael` → `~/lab-runner`, `homelab-iac` → `~/homelab-iac`. Any other repo name is rejected.

### Data Flow

```
User Prompt → classify_tier() → Tier assigned
  → Tool selected (keyword match or model decision)
    → tool.run(**kwargs)
      → Result returned to user or fed back to model
```

---

## 3. Incremental RAG Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps a Qdrant vector database on Orin Nano (port **8002**) up to date with the contents of two canonical Git repositories: `homelab-iac` and `lab-runner`. It uses SHA-256 hashing to detect changed files and only re-indexes what's new or modified.

### How It Works

| Step | Detail |
|------|--------|
| **Collection** | Recursively scans both repos for `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`, and specific files like `inventory.json` and `static/sw.js` |
| **Hash comparison** | Each file's text is hashed (SHA-256, first 16 chars). Hashes are cached at `~/.cache/raphael_rag_hashes.json`. Only files whose hash differs from the cache (or all files on `reset=True`) are queued for indexing |
| **Batch upload** | Changed docs are sent in batches of **15** to `http://{ORIN_NANO_HOST}:8002/index` via POST with a JSON payload `{"docs": [...], "reset": bool}` |
| **Cache update** | After successful upload, the new hash map is written to disk for the next incremental run |

### Ports & Endpoints

| Component | Host | Port | Protocol |
|-----------|------|------|----------|
| Raphael Router (triage LLM) | Orin Nano | 8085 | HTTP (OpenAI-compatible) |
| Qdrant RAG Index | Orin Nano | 8002 | HTTP (POST `/index`) |

### Integration with `git_sync`

Every successful `git_sync` push automatically triggers `sync_rag.run(reset=False)`. This means the RAG index is never stale relative to the canonical repos—any commit pushed by Raphael immediately propagates to the vector store.

---

## Summary Table

| Subsystem | File | Trigger | Output |
|-----------|------|---------|--------|
| Tier Triage | `router_triage.py` | Every incoming prompt | Tier label (CHAT/CODE/STRATEGY) |
| Tool Loop | `tools/*.py` | Tier + keyword/model selection | Tool execution result |
| RAG Sync | `sync_rag.py` | Manual call or post-`git_sync` | Updated Qdrant index on Orin Nano:8002 |
| Git Sync | `git_sync.py` | User request or automated | Committed/pushed repo + RAG refresh |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:13 UTC.*
