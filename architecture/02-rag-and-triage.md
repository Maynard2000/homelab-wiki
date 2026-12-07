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
6. **LLM fallback** — If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's OpenAI-compatible endpoint (`ROUTER_URL/chat/completions`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The system prompt instructs the model to reply with only one word.
7. **Final fallback** — If the LLM call fails or returns an unparseable response, a secondary strategy-keyword check defaults to STRATEGY or CODE.

### Deployment

- **Service**: `raphael-router.service` on port **8085**
- **Config dependency**: Imports `ROUTER_URL` from `config.py`
- **Watched by**: The wiki planner (`_wiki_planner.py`) monitors `router_triage.py` for changes and triggers re-indexing

---

## 2. Incremental RAG Pipeline (`sync_rag.py`)

### What It Does

`sync_rag.py` keeps the Qdrant vector database on `orin-nano` in sync with the canonical Git repositories (`homelab-iac` and `lab-runner`). It performs **incremental updates**—only files whose content has changed since the last sync are re-indexed.

### How It Works

| Step | Detail |
|------|--------|
| **Source collection** | Recursively walks `~/homelab-iac` and `~/lab-runner`, collecting files with extensions `.md`, `.yaml`, `.yml`, `.py`. Skips directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Also skips `inventory.json` and `static/sw.js`. |
| **Hash comparison** | Each file's text is SHA-256 hashed (first 16 hex chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only files whose digest differs from the cache are queued for indexing. |
| **Batch upsert** | Changed documents are sent in batches of 15 to `http://{ORIN_NANO_HOST}:8002/index` via POST. The first batch carries `reset: true` if a full rebuild was requested. |
| **Cache update** | After successful upsert, the new hash map is written to disk for the next incremental run. |

### Reset Mode

When called with `reset=True`, the first batch instructs the Qdrant endpoint to wipe the collection before inserting, enabling a full rebuild.

### Return Value

Returns a human-readable summary string, e.g.:
> `RAG sync complete: updated 3 changed doc(s) (12 chunks; 47 unchanged).`

---

## 3. Git Sync & RAG Coupling (`git_sync.py`)

### What It Does

`git_sync.py` is a tool that stages, commits, and pushes changes in one of two allowed repositories:

| Repo Key | Local Path |
|----------|-----------|
| `raphael` | `~/lab-runner` |
| `homelab-iac` | `~/homelab-iac` |

### Data Flow

```
User prompt → classify_tier() → CODE tier → git_sync tool invoked
    → git add . → git commit → git push
    → sync_rag.run(reset=False)  ← automatic RAG re-index
    → response string returned
```

The critical coupling: **every successful git push automatically triggers an incremental RAG sync**, ensuring the vector store never drifts behind the canonical source.

---

## 4. Wiki Planner Integration (`_wiki_planner.py`)

The wiki planner defines page-generation jobs that watch specific files for changes. For the triage/RAG pipeline, it monitors:

- `router_triage.py`
- `web.py`
- `sync_rag.py`
- `git_sync.py`

When any watched file changes, the planner re-generates the corresponding wiki page using a RAG query against the Qdrant index, pulling in the latest source code as context.

---

## 5. End-to-End Data Flow Summary

```
┌─────────────┐     ┌──────────────────┐     ┌────────────────┐
│  User Prompt │────▶│ classify_tier()  │────▶│ Tier Decision  │
└─────────────┘     │ (router_triage)  │     │ CHAT/CODE/STRAT│
                    └──────────────────┘     └───────┬────────┘
                                                     │
                    ┌───────────────────────────────┘
                    ▼
         ┌─────────────────────┐
         │  Model Execution    │  (tool loop for CODE/STRATEGY)
         │  + Tool Dispatch    │
         └────────┬────────────┘
                  │ (if git_sync invoked)
                  ▼
         ┌─────────────────────┐     ┌─────────────────────────┐
         │  git add/commit/push │────▶│ sync_rag.run(reset=F)   │
         └─────────────────────┘     │  → hash diff → batch    │
                                     │    upsert to Qdrant     │
                                     └─────────────────────────┘
```

This architecture guarantees that every knowledge change committed to Git is immediately reflected in the RAG index, and every user prompt is intelligently routed based on complexity and intent.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:43 PM EST.*
