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

`sync_rag.py` keeps the Qdrant vector database on **orin-nano** synchronized with the canonical Git repositories (`homelab-iac` and `lab-runner`). It performs **incremental updates**—only files whose content has changed since the last sync are re-indexed, making repeated runs fast.

### How It Works

| Step | Detail |
|------|--------|
| **Source repos** | `~/homelab-iac` and `~/lab-runner` |
| **Allowed extensions** | `.md`, `.yaml`, `.yml`, `.py` |
| **Skipped directories** | `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage` |
| **Skipped files** | `inventory.json`, `static/sw.js` |
| **Change detection** | SHA-256 hash (first 16 hex chars) of each file's text, cached in `~/.cache/raphael_rag_hashes.json` |
| **Batch size** | 15 documents per HTTP POST |
| **Index endpoint** | `http://{ORIN_NANO_HOST}:8002/index` |
| **Timeout** | 30 seconds per batch |
| **Reset mode** | When `reset=True`, the first batch includes `"reset": true` to wipe the collection before re-inserting |

### Data Flow

```
File system (homelab-iac + lab-runner)
  → _collect_repo_docs() walks trees, reads text
  → SHA-256 diff against hash cache
  → Changed docs batched (15/batch)
  → POST to orin-nano:8002/index
  → Qdrant upserts vectors
  → Hash cache updated on disk
```

### Return Messages

- **No changes**: `"RAG up-to-date: 0 changed files (N checked)."`
- **Success**: `"RAG sync complete: updated X changed doc(s) (Y chunks; Z unchanged)."`
- **Failure**: `"RAG sync failed: <exception>"`

---

## 3. Git Sync & RAG Coupling (`git_sync.py`)

### What It Does

`git_sync.py` is the tool that stages, commits, and pushes changes in either `lab-runner` (aliased as "raphael") or `homelab-iac`. Crucially, **after a successful push it automatically triggers `sync_rag.run(reset=False)`**, ensuring the vector index reflects the just-pushed state without a separate manual step.

### Execution Sequence

1. Validate repo name against `ALLOWED_REPOS` dict
2. `git add .` in the target directory
3. `git diff --cached --quiet` — bail if nothing staged
4. `git commit -m <message>`
5. `git push` (15-second timeout)
6. **Call `sync_rag_run(reset=False)`** — incremental RAG update
7. Return combined status string

### Allowed Repos

| Alias | Path |
|-------|------|
| `raphael` | `~/lab-runner` |
| `homelab-iac` | `~/homelab-iac` |

---

## 4. Wiki Context & Planner Integration

The `_wiki_planner.py` module defines structured wiki-generation tasks. Each task specifies:

- A **slug** (output page path)
- A **RAG query** to retrieve relevant context
- A list of **canonical files** to include verbatim
- A **watch list** of files whose changes should trigger regeneration

For example, the triage/tool-loop wiki page watches `router_triage.py`, `web.py`, `sync_rag.py`, and `git_sync.py`. When any of these change, the planner knows to regenerate the corresponding wiki section.

---

## 5. End-to-End Data Flow Summary

```
User Prompt
  │
  ▼
classify_tier()  ── keyword/length/LLM ──►  CHAT | CODE | STRATEGY
  │
  ▼
Downstream model (3B / 14B / 32B)
  │
  ▼
Tool execution (if CODE/STRATEGY tier)
  │
  ├── git_sync ──► commit+push ──► sync_rag (incremental)
  │                                      │
  │                                      ▼
  │                              orin-nano:8002/index (Qdrant)
  │
  └── Other tools (hardware scan, service restart, etc.)
```

---

## Key Ports & Endpoints

| Service | Host | Port | Role |
|---------|------|------|------|
| Raphael Router | localhost | 8085 | LLM inference + triage fallback |
| Qdrant RAG Index | orin-nano | 8002 | Vector upsert/query |

---

## Design Principles

- **Fail-fast triage**: keyword rules resolve most prompts in <1 ms; the LLM fallback is capped at 2.5 s.
- **Incremental by default**: RAG sync only re-indexes changed files, avoiding expensive full rebuilds.
- **Git as source of truth**: the hash cache is a performance optimization, not a correctness guarantee—`reset=True` can always force a full rebuild.
- **Tight coupling of git → RAG**: every push automatically triggers an index update, eliminating drift between code and knowledge base.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:18 UTC.*
