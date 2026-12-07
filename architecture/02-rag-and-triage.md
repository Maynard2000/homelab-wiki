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
6. **LLM fallback** — If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's OpenAI-compatible endpoint (`ROUTER_URL/chat/completions`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.
7. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to **CODE**.

### Under the Hood

- **Config dependency**: Imports `ROUTER_URL` from `config.py` to reach the local inference router.
- **Network call**: Uses `urllib.request` (no external HTTP library) to POST JSON to `{ROUTER_URL}/chat/completions`.
- **System prompt**: A compact instruction (`TRIAGE_SYSTEM`) tells the 3B model to reply with exactly one word.
- **Performance**: The entire heuristic chain runs in microseconds; only ambiguous prompts incur the ~2.5s LLM call.

---

## 2. Tool Execution Loop

### What It Does

Once a tier is assigned, the request enters the tool loop. Tools are Python modules under `lab-runner/tools/` that perform real actions—SSH into hosts, run Ansible playbooks, query hardware, manage git repos, or search the RAG index. The tool loop selects the appropriate tool based on the model's function-call output, executes it, and feeds results back.

### Key Tools in the Loop

| Tool | File | Purpose |
|------|------|---------|
| `sync_rag` | `tools/sync_rag.py` | Rebuild or incrementally update the Qdrant RAG index |
| `git_sync` | `tools/git_sync.py` | Stage, commit, and push changes in allowed repos |
| `_wiki_context` | `tools/_wiki_context.py` | Generate wiki page context from source files |
| `_wiki_planner` | `tools/_wiki_planner.py` | Plan and orchestrate wiki page generation |

### Git Sync Tool (`git_sync.py`)

This tool automates the commit-and-push workflow:

1. Validates the target repo against an allowlist (`raphael` → `~/lab-runner`, `homelab-iac` → `~/homelab-iac`).
2. Runs `git add .` in the target directory.
3. Checks `git diff --cached --quiet`—if no staged changes exist, returns early.
4. Commits with the provided message (default: "Update via Raphael").
5. Pushes with a 15-second timeout.
6. **Chains into `sync_rag.run(reset=False)`** to immediately re-index any changed files into the RAG store.

This chaining is critical: every git push automatically triggers a RAG refresh, keeping the knowledge base current without manual intervention.

---

## 3. Incremental RAG Pipeline (`sync_rag.py`)

### What It Does

The RAG sync tool maintains a vector search index (Qdrant) on the `orin-nano` host. It performs **incremental updates**—only files whose content has changed since the last sync are re-indexed, making full syncs fast even as the repos grow.

### Data Flow

```
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│  homelab-iac/   │     │  ~/.cache/            │     │  orin-nano:8002 │
│  lab-runner/    │────▶│  raphael_rag_hashes   │────▶│  Qdrant /index  │
│  (.md .py .yml) │     │  (SHA-256 cache)      │     │  (vector store) │
└─────────────────┘     └──────────────────────┘     └─────────────────┘
```

### How It Works Step-by-Step

1. **Collect documents** — Recursively walks both `~/homelab-iac` and `~/lab-runner`, filtering to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`) and skipping directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Also skips `inventory.json` and `static/sw.js` by explicit path.

2. **Hash comparison** — Each file's text is SHA-256 hashed (first 16 hex chars). The hash is compared against the cache at `~/.cache/raphael_rag_hashes.json`. Files with matching hashes are skipped.

3. **Batch upsert** — Changed files are sent in batches of 15 to `http://{ORIN_NANO_HOST}:8002/index` via POST. Each batch payload is `{"docs": [...], "reset": bool}`. The `reset` flag is only true on the first batch of a full reset.

4. **Cache update** — After successful indexing, the new hash map is written to disk, ensuring the next run only processes genuinely new changes.

### Configuration

| Parameter | Value |
|-----------|-------|
| Index endpoint | `http://{ORIN_NANO_HOST}:8002/index` |
| Hash cache path | `~/.cache/raphael_rag_hashes.json` |
| Batch size | 15 documents per request |
| Timeout | 30 seconds per batch |
| Allowed extensions | `.md`, `.yaml`, `.yml`, `.py` |

---

## 4. How It All Wires Together

### End-to-End Request Flow

1. **User prompt** arrives at the lab-runner web interface.
2. **`classify_tier()`** runs the heuristic cascade → assigns CHAT, CODE, or STRATEGY.
3. The prompt is forwarded to the appropriate model tier.
4. If the model invokes a tool (e.g., `git_sync`, `sync_rag`), the tool loop executes it.
5. `git_sync` commits changes and **automatically calls `sync_rag`**, which diffs file hashes and pushes only changed documents to Qdrant on `orin-nano`.
6. Subsequent RAG queries hit the freshly updated vector store.

### Wiki Generation Integration

The `_wiki_planner.py` module defines page specs with `watch` lists (e.g., `["router_triage.py", "web.py", "sync_rag.py", "git_sync.py"]`). When any watched file changes, the planner triggers regeneration of the corresponding wiki page, pulling fresh context from source files and the RAG index. This closes the loop: code changes → git push → RAG sync → wiki update → improved future answers.

### Key Ports & Hosts

| Component | Host | Port | Role |
|-----------|------|------|------|
| Inference Router | (local) | varies | OpenAI-compatible API for triage & model routing |
| Qdrant Vector Store | `orin-nano` | 8002 | Document indexing and semantic search |

This architecture ensures that every layer—from prompt classification through tool execution to knowledge indexing—stays automatically synchronized with the current state of the homelab's code and documentation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:19 AM EST.*
