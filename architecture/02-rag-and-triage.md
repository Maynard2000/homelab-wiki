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
6. **LLM fallback** — If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's OpenAI-compatible endpoint (`ROUTER_URL/chat/completions`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is scanned for the first occurrence of CHAT, CODE, or STRATEGY.
7. **Final default** — If the LLM call fails or returns nothing parseable, the function falls back to a second check of strategy triggers; if none match, it defaults to **CODE**.

### Key Implementation Details

- **No external dependencies** — uses only `urllib.request` and `json` from the standard library.
- **Configuration** — the `ROUTER_URL` is imported from `config.py`, keeping the endpoint address decoupled from logic.
- **System prompt** — a concise instruction (`TRIAGE_SYSTEM`) tells the 3B model to reply with exactly one word, minimizing token waste.

---

## 2. Tool Execution Loop (`git_sync.py` & Tool Registry)

### What It Does

Once a prompt is classified, the runner dispatches it to the appropriate model tier. When the model requests a tool (e.g., "run git_sync", "check hardware status"), the tool loop executes it and feeds results back. The `git_sync.py` tool is a representative example of this pattern.

### `git_sync` Tool

| Property | Value |
|----------|-------|
| **Allowed repos** | `raphael` (→ `~/lab-runner`), `homelab-iac` (→ `~/homelab-iac`) |
| **Actions** | `git add .` → check staged diff → `git commit -m <msg>` → `git push` (15s timeout) |
| **Post-action** | Automatically calls `sync_rag.run(reset=False)` to update the RAG index after a successful push |
| **Safety** | Rejects any repo not in the allowlist; skips commit if no staged changes exist |

### Tool Registry & Wiki Planner

The `_wiki_planner.py` module maintains a structured registry of wiki-generation tasks. Each entry defines:

- **slug** — the output page path (e.g., `tools/03-tool-registry.md`)
- **rag_query** — a semantic search string used to pull relevant context
- **files** — canonical source files to include (e.g., `router_triage.py`, `sync_rag.py`, `git_sync.py`)
- **watch** — file/directory globs that trigger regeneration when changed
- **extra_context** — dynamically generated content like the full tool table

This registry is what drives periodic wiki reviews: when a watched file changes, the planner knows which pages to regenerate and what source material to feed the model.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps a **Qdrant** vector database (hosted on `orin-nano`, port **8002**) up to date with the latest content from two canonical repositories: `homelab-iac` and `lab-runner`. It uses SHA-256 hashing to detect changes and only re-indexes files that have actually changed.

### Data Flow

```
┌─────────────────┐         ┌──────────────────────┐        ┌─────────────────┐
│  ~/homelab-iac  │──rglob──│                      │  POST   │  Qdrant on     │
│  ~/lab-runner   │──rglob──│   sync_rag.py        │────────▶│  orin-nano:8002 │
└─────────────────┘         │                      │ batches │                 │
                            │  SHA-256 hash cache  │ of 15   └─────────────────┘
                            │  ~/.cache/           │
                            │  raphael_rag_hashes  │
                            └──────────────────────┘
```

### Filtering Rules

| Rule | Detail |
|------|--------|
| **Allowed extensions** | `.md`, `.yaml`, `.yml`, `.py` |
| **Skipped directories** | `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage` |
| **Skipped files** | `inventory.json`, `static/sw.js` |
| **Empty files** | Silently skipped |

### Incremental Logic

1. **Collect** — walk both repos with `rglob("*")`, apply filters, read file text.
2. **Hash** — compute a 16-character SHA-256 digest per file, keyed by `source/path`.
3. **Diff** — compare against the previous hash cache (`~/.cache/raphael_rag_hashes.json`). Only files with a changed digest (or all files if `reset=True`) are queued.
4. **Upsert** — send changed docs to `http://{ORIN_NANO_HOST}:8002/index` in batches of 15, with a 30-second timeout per batch. The first batch carries the `reset` flag if a full rebuild was requested.
5. **Persist** — write the new hash map to disk so the next run can diff again.

### Return Messages

- **No changes:** `"RAG up-to-date: 0 changed files (N checked)."`
- **Success:** `"RAG sync complete: updated X changed doc(s) (Y chunks; Z unchanged)."`
- **Failure:** `"RAG sync failed: <exception>"`

---

## 4. How It All Wires Together

| Component | File | Network / Port | Trigger |
|-----------|------|----------------|---------|
| Triage classifier | `router_triage.py` | Calls `ROUTER_URL/chat/completions` (OpenAI-compatible, 2.5s timeout) | Every incoming user prompt |
| Git sync tool | `git_sync.py` | `git push` (remote origin, 15s timeout) | Model tool-call or manual invocation |
| RAG indexer | `sync_rag.py` | `http://{ORIN_NANO_HOST}:8002/index` (30s timeout per batch) | Called automatically after `git_sync`; also callable standalone |
| Wiki planner | `_wiki_planner.py` | N/A (local file reads) | Periodic review or file-watch trigger |

### End-to-End Request Flow

1. **User prompt** arrives at the runner.
2. `classify_tier()` evaluates it through the cascading rules → returns CHAT, CODE, or STRATEGY.
3. The prompt is forwarded to the corresponding model tier (3B, 14B, or 32B/35B).
4. If the model invokes a tool (e.g., `git_sync`), the tool loop executes it.
5. After a successful `git_sync`, `sync_rag` runs automatically, hashing and upserting changed files into Qdrant on `orin-nano`.
6. The wiki planner, watching the same files, flags affected wiki pages for regeneration on the next periodic review cycle.

This tight coupling—triage → model → tool → RAG sync → wiki refresh—ensures the knowledge base never drifts from the canonical Git state, and every response is grounded in the latest indexed content.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:44 AM EST.*
