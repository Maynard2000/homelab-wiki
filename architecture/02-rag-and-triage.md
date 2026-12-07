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
6. **LLM fallback** — If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's OpenAI-compatible endpoint (`ROUTER_URL/chat/completions`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is scanned for the first occurrence of "CHAT", "CODE", or "STRATEGY".
7. **Hard default** — If the LLM call fails or returns nothing parseable, the function falls back to a final strategy-keyword check; if that also misses, it defaults to **CODE**.

### Key Implementation Details

- **No external dependencies** — uses only `urllib.request` and `json` from the standard library.
- **Config source** — `ROUTER_URL` is imported from `config.py`, pointing to the local Qwen inference server.
- **System prompt** — A concise instruction (`TRIAGE_SYSTEM`) tells the 3B model to reply with exactly one word.

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request enters the tool loop. Tools are Python modules under `lab-runner/tools/` that expose a `run()` function. The loop selects the appropriate tool based on the classified tier and the user's intent, executes it, and returns the result.

### Key Tools in the Pipeline

| Tool | File | Purpose |
|------|------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, push changes in allowed repos, then trigger RAG sync |
| `_wiki_context` | `tools/_wiki_context.py` | Gather wiki page context from canonical files and triage logic |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan incremental wiki page generation with file watches and RAG queries |

### Tool Wiring

- **`git_sync`** calls `sync_rag.run(reset=False)` after a successful push, ensuring the RAG index stays current with every commit.
- **`_wiki_planner`** defines page specs with `watch` lists (e.g., `["router_triage.py", "web.py", "sync_rag.py", "git_sync.py"]`) and `rag_query` strings, enabling incremental regeneration when source files change.
- **`_wiki_context`** pulls in `router_triage.py` and `sync_rag.py` as grounding context for generated wiki pages.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool keeps a **Qdrant** vector database on `orin-nano` (port **8002**) up to date with the latest content from two canonical repositories: `homelab-iac` and `lab-runner`. It uses SHA-256 hashing to detect changed files and only re-indexes what's new.

### How It Works

| Step | Detail |
|------|--------|
| **Source collection** | Recursively scans `~/homelab-iac` and `~/lab-runner` for `.md`, `.yaml`, `.yml`, `.py` files |
| **Exclusions** | Skips `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`, plus `inventory.json` and `static/sw.js` |
| **Hash comparison** | Computes a 16-char SHA-256 digest per file; compares against `~/.cache/raphael_rag_hashes.json` |
| **Batch upsert** | Sends changed docs in batches of **15** to `http://{ORIN_NANO_HOST}:8002/index` via POST |
| **Reset flag** | On first batch with `reset=True`, the Qdrant collection is wiped before insertion |
| **Cache update** | Writes new hash map to disk after successful sync |

### Data Flow

```
User prompt → classify_tier() → tier assigned
                                      ↓
                              Tool selected & run()
                                      ↓
                    git_sync → commit/push → sync_rag.run()
                                      ↓
                    Scan repos → hash diff → batch POST to orin-nano:8002
                                      ↓
                              Qdrant index updated
```

### Ports & Endpoints

| Service | Host | Port | Role |
|---------|------|------|------|
| Qwen router (LLM) | local | via `ROUTER_URL` | Triage classification & chat |
| Qdrant RAG index | `orin-nano` | **8002** | Vector storage & retrieval |

---

## Summary

The three subsystems form a closed loop: triage routes prompts, tools execute actions, and `git_sync` triggers `sync_rag` to keep the knowledge base fresh. Every commit automatically propagates to the vector index, ensuring the next RAG-augmented response reflects the latest state of the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:35 AM EST.*
