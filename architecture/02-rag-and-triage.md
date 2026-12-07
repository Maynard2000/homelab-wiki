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
7. **Final default** — If the LLM call fails or returns nothing useful, the function falls back to a final strategy-keyword check; if that also misses, it defaults to **CODE**.

### How It's Wired

- **Config dependency**: imports `ROUTER_URL` from `config.py` (the OpenAI-compatible endpoint on the router host).
- **No external service calls** beyond the optional LLM fallback in step 6.
- **Consumed by**: `web.py` (the main request handler), which calls `classify_tier(prompt)` before dispatching to the appropriate model tier.

---

## 2. Tool Execution Loop

### What It Does

Once a prompt is classified as **CODE** or **STRATEGY**, Raphael can invoke tools—Python functions that perform real actions on the homelab (git operations, RAG sync, hardware scans, service restarts, etc.). The tool loop selects the right tool, passes arguments, and returns the result.

### Key Tools in the Pipeline

| Tool | File | Purpose |
|------|------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, and push changes in allowed repos |
| `_wiki_context` | `tools/_wiki_context.py` | Extract wiki documentation context for RAG queries |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan and orchestrate wiki page generation |

### The `git_sync` Tool in Detail

The `git_sync` tool is the primary mechanism for persisting changes. It:

1. Validates the target repo against an allowlist (`raphael` → `~/lab-runner`, `homelab-iac` → `~/homelab-iac`)
2. Runs `git add .` in the target directory
3. Checks `git diff --cached --quiet` — if no staged changes, returns early
4. Commits with the provided message
5. Pushes to remote (15-second timeout)
6. **Automatically triggers `sync_rag.run(reset=False)`** to update the RAG index after every successful push

This last step is critical: every git commit immediately propagates to the vector database, ensuring the knowledge base never drifts behind the canonical source.

---

## 3. Incremental RAG Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps the Qdrant vector database on `orin-nano` (port 8002) in sync with the canonical Git repositories. It uses SHA-256 hashing to detect changed files and only re-indexes what's new or modified.

### Data Flow

```
~/homelab-iac/**/*.md|yaml|yml|py  ─┐
                                    ├─► _collect_repo_docs() ─► hash comparison ─► batched POST to orin-nano:8002/index
~/lab-runner/**/*.md|yaml|yml|py  ─┘
```

### Configuration & Constraints

| Parameter | Value |
|-----------|-------|
| Index endpoint | `http://{ORIN_NANO_HOST}:8002/index` |
| Hash cache | `~/.cache/raphael_rag_hashes.json` |
| Allowed extensions | `.md`, `.yaml`, `.yml`, `.py` |
| Skipped directories | `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage` |
| Skipped files | `inventory.json`, `static/sw.js` |
| Batch size | 15 documents per HTTP POST |
| Timeout | 30 seconds per batch |

### Incremental Logic

1. **Collect** — Walk both repos (`homelab-iac` and `lab-runner`), gather all eligible files, read their text content.
2. **Hash** — Compute a SHA-256 digest (first 16 hex chars) of each file's text. Compare against the cached hash file.
3. **Diff** — Only files whose digest changed (or all files if `reset=True`) are queued for indexing.
4. **Upsert** — Send changed documents in batches of 15 to the Qdrant index endpoint. The first batch carries `reset: true` if a full rebuild was requested.
5. **Persist** — Write the new hash map to `~/.cache/raphael_rag_hashes.json` so the next run can diff again.

### Integration Points

- **Called by `git_sync`** after every successful commit/push (automatic, no user action needed).
- **Called directly** when a user says "sync rag" or "rebuild index" (triggered via the CODE tier tool loop).
- **Wiki planner** (`_wiki_planner.py`) watches `router_triage.py`, `web.py`, `sync_rag.py`, and `git_sync.py` for changes and regenerates documentation pages accordingly.

---

## 4. End-to-End Request Flow

```
User Prompt
    │
    ▼
classify_tier()  ──► CHAT ──► Qwen 2.5-3B (direct response)
    │
    ├──► CODE ──► 14B/Tactician + tool execution (git_sync, sync_rag, hardware scan, etc.)
    │
    └──► STRATEGY ──► 32B/35B/Strategist (deep reasoning, multi-file planning)
```

After any tool execution that modifies files, `git_sync` commits and pushes, then `sync_rag` updates the vector index—closing the loop so the next RAG query sees fresh data.

---

## 5. Summary Table

| Component | File | Role | Trigger |
|-----------|------|------|---------|
| Tier Triage | `router_triage.py` | Classify prompt → CHAT/CODE/STRATEGY | Every incoming request |
| Git Sync | `tools/git_sync.py` | Commit + push + auto-RAG-update | User says "deploy", "git push", etc. |
| RAG Sync | `tools/sync_rag.py` | Incremental vector index update | After git_sync, or manual "sync rag" |
| Wiki Planner | `tools/_wiki_planner.py` | Regenerate docs on source changes | File watcher on key modules |

This architecture ensures Raphael always routes intelligently, acts safely through allowlisted tools, and maintains a self-healing knowledge base that stays current with every change.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:08 AM EST.*
