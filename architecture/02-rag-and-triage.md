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
- **No external dependencies**: uses only `urllib.request` and `json` from the standard library

---

## 2. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index running on `orin-nano`. It scans two canonical Git repositories—`homelab-iac` and `lab-runner`—and pushes only changed files to the index, skipping unchanged ones via a SHA-256 hash cache.

### How It Works

| Aspect | Detail |
|--------|--------|
| **Index endpoint** | `http://{ORIN_NANO_HOST}:8002/index` |
| **Hash cache** | `~/.cache/raphael_rag_hashes.json` |
| **Allowed extensions** | `.md`, `.yaml`, `.yml`, `.py` |
| **Skipped directories** | `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage` |
| **Batch size** | 15 documents per HTTP POST |
| **Timeout** | 30 seconds per batch |
| **Reset mode** | When `reset=True`, the first batch sends `"reset": true` to wipe the collection before re-indexing |

### Data Flow

1. `_collect_repo_docs()` walks both repos (`~/homelab-iac` and `~/lab-runner`), filtering by extension and skip-list.
2. Each file's content is hashed (SHA-256, first 16 hex chars).
3. The hash cache is compared; only files with a changed digest (or all files in reset mode) are queued.
4. Queued documents are POSTed in batches of 15 to the Qdrant index endpoint.
5. On success, the hash cache is rewritten with the new digests.

### Return Value

The function returns a human-readable string summarizing the outcome, e.g.:

> `RAG sync complete: updated 3 changed doc(s) (12 chunks; 47 unchanged).`

---

## 3. Git Sync & RAG Coupling (`git_sync.py`)

### What It Does

The `git_sync` tool stages, commits, and pushes changes in one of two allowed repositories (`raphael` → `~/lab-runner`, `homelab-iac` → `~/homelab-iac`). Crucially, **after a successful push it automatically triggers `sync_rag.run(reset=False)`**, ensuring the vector index stays in sync with the latest committed state.

### Execution Sequence

```
git add . → git diff --cached --quiet → git commit -m <msg> → git push → sync_rag.run()
```

If there are no staged changes (`git diff --cached --quiet` returns 0), the tool short-circuits with a "No changes" message and does **not** invoke RAG sync.

### Allowed Repositories

| Key | Local Path |
|-----|-----------|
| `raphael` | `~/lab-runner` |
| `homelab-iac` | `~/homelab-iac` |

---

## 4. Wiki Planner & Watch Integration (`_wiki_planner.py`)

The wiki planner defines page-generation jobs that watch specific files for changes. Each job specifies:

- **Slug** — the output page path
- **RAG query** — semantic search query to pull context
- **Files** — canonical source files to include verbatim
- **Watch list** — files whose modification triggers regeneration

For example, the triage/RAG pipeline page watches `router_triage.py`, `web.py`, `sync_rag.py`, and `git_sync.py`. When any of these change, the planner re-runs the associated RAG query and regenerates the wiki page with fresh context.

---

## 5. End-to-End Data Flow

```
User Prompt
    │
    ▼
classify_tier()  ──►  CHAT / CODE / STRATEGY
    │                       │
    │                       ▼
    │               Route to tier model
    │               (tool loop executes)
    │                       │
    │                       ▼
    │               git_sync (if changes)
    │                       │
    │                       ▼
    │               sync_rag.run()
    │                       │
    │                       ▼
    │               Qdrant index @ :8002
    │
    ▼
Next prompt benefits from updated RAG context
```

---

## Summary Table

| Component | File | Port/Endpoint | Trigger |
|-----------|------|---------------|---------|
| Tier Triage | `router_triage.py` | `ROUTER_URL` (8085) | Every incoming prompt |
| RAG Sync | `sync_rag.py` | `orin-nano:8002/index` | Manual or post-git-push |
| Git Sync | `git_sync.py` | N/A (subprocess) | Tool invocation by model |
| Wiki Planner | `_wiki_planner.py` | N/A | File-watch events |

This architecture ensures that every knowledge update—whether a new runbook, a config change, or a code fix—is committed, pushed, indexed, and available for retrieval before the next user prompt arrives.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:10 PM EST.*
