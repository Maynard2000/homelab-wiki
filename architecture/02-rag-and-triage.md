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

## 2. Tool Execution Loop (`git_sync.py` & Tool Registry)

### What It Does

The tool loop is the execution layer that fires after triage. When a CODE-tier prompt requires a side-effect (file changes, deployments, knowledge sync), Raphael invokes a registered tool. Two key tools are visible in the canonical source:

### `git_sync.py`

| Aspect | Detail |
|--------|--------|
| Purpose | Stage, commit, and push changes in an allowed local repo |
| Allowed repos | `raphael` → `~/lab-runner`, `homelab-iac` → `~/homelab-iac` |
| Mechanism | `subprocess.run` calls to `git add .`, `git diff --cached --quiet`, `git commit -m`, `git push` (15s timeout) |
| Post-action | Automatically triggers `sync_rag.run(reset=False)` after a successful push |
| Safety | Rejects any repo not in `ALLOWED_REPOS`; skips commit if no staged diff exists |

### Tool Registry & Wiki Planner

The `_wiki_planner.py` module defines a structured catalog of wiki-generation tasks. Each entry specifies:

- **slug** — output page path
- **rag_query** — semantic search query for context retrieval
- **files** — canonical source files to read directly
- **watch** — file paths that trigger regeneration when modified (e.g., `router_triage.py`, `web.py`, `sync_rag.py`, `git_sync.py`)
- **extra_context** — dynamically generated context strings (e.g., tool table, triage source code)

This means the wiki itself is regenerated incrementally: when a watched file changes, only the affected wiki pages are rebuilt.

---

## 3. Incremental RAG Pipeline (`sync_rag.py`)

### What It Does

`sync_rag.py` keeps the Qdrant vector database on Orin Nano current with the latest file contents from both repos—without re-indexing unchanged files.

### How It Works (Step by Step)

| Step | Action | Detail |
|------|--------|--------|
| 1 | **Collect** | Recursively walks `~/homelab-iac` and `~/lab-runner` for files with extensions `.md`, `.yaml`, `.yml`, `.py` |
| 2 | **Filter** | Skips directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`; skips files `inventory.json`, `static/sw.js` |
| 3 | **Hash** | Computes SHA-256 (first 16 hex chars) of each file's text content |
| 4 | **Diff** | Compares against `~/.cache/raphael_rag_hashes.json` (previous run's hash map) |
| 5 | **Upsert** | Sends changed docs in batches of 15 to `http://{ORIN_NANO_HOST}:8002/index` via POST with JSON payload `{"docs": [...], "reset": bool}` |
| 6 | **Persist** | Writes new hash map to cache file for next incremental run |

### Key Parameters

| Parameter | Value |
|-----------|-------|
| Index endpoint | `http://{ORIN_NANO_HOST}:8002/index` |
| Batch size | 15 documents per request |
| Request timeout | 30 seconds |
| Hash cache path | `~/.cache/raphael_rag_hashes.json` |
| Allowed extensions | `.md`, `.yaml`, `.yml`, `.py` |
| Reset mode | Full re-index when `reset=True`; first batch carries `"reset": true` |

### Return Messages

- **No changes**: `"RAG up-to-date: 0 changed files (N checked)."`
- **Success**: `"RAG sync complete: updated X changed doc(s) (Y chunks; Z unchanged)."`
- **Failure**: `"RAG sync failed: <exception>"`

---

## 4. How It All Wires Together

```
User Prompt
    │
    ▼
┌─────────────────────┐
│  classify_tier()    │  ← router_triage.py
│  (keyword → LLM)    │
└────────┬────────────┘
         │ tier = CHAT | CODE | STRATEGY
         ▼
┌─────────────────────┐
│  Model Dispatch     │  (3B / 14B / 32B via router :8085)
└────────┬────────────┘
         │ if tool needed
         ▼
┌─────────────────────┐
│  Tool Execution     │  ← git_sync.py, sync_rag.py, etc.
└────────┬────────────┘
         │ after git push
         ▼
┌─────────────────────┐
│  sync_rag.run()     │  ← incremental hash diff → Qdrant :8002
└─────────────────────┘
```

### Data Flow Summary

1. **Prompt arrives** at `web.py` (the web interface).
2. **Triage** classifies the tier using `classify_tier()` — zero-cost keyword checks first, LLM fallback only when ambiguous.
3. **Model responds** — the appropriate tier model generates the answer, potentially invoking tools.
4. **Tool fires** — if a git operation is needed, `git_sync.py` commits and pushes.
5. **RAG syncs** — `git_sync` automatically calls `sync_rag.run()` post-push, which hashes all files, diffs against cache, and upserts only changed documents into Qdrant on Orin Nano port 8002.
6. **Wiki regenerates** — the `_wiki_planner` watches key files and rebuilds affected wiki pages when their sources change.

### Port & Service Map

| Component | Host | Port | Protocol |
|-----------|------|------|----------|
| Raphael Router (LLM inference) | Orin Nano | 8085 | HTTP (OpenAI-compatible) |
| Qdrant Vector DB (RAG index) | Orin Nano | 8002 | HTTP (JSON upsert API) |
| Web Interface | Lab-runner host | — | HTTP (user-facing) |

### File Watch → Regeneration Triggers

From `_wiki_planner.py`, the following files trigger wiki page rebuilds when modified:

- `router_triage.py`
- `web.py`
- `sync_rag.py`
- `git_sync.py`
- `tools/` directory (for tool registry page)

This ensures documentation never drifts from implementation—the wiki is a living artifact regenerated on every relevant commit.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:33 UTC.*
