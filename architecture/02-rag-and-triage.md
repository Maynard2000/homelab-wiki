# Tier-0 Capability Gate, Context Budget & RAG Pipeline

## Overview

Raphael's request-handling architecture rests on four tightly coupled subsystems: the **tier triage classifier**, the **capability gate**, the **context budget manager**, and an **incremental RAG indexing pipeline**. Together they ensure every user prompt is routed to the right model tier, gated for tool availability, kept within token limits, and grounded in the latest knowledge base. This deep-dive explains what each component does, how it is wired, and how data flows between them.

---

## 1. Tier Triage Classifier (`router_triage.py`)

The triage classifier is the first gate every incoming prompt passes through. It assigns exactly one tier—**CHAT**, **CODE**, or **STRATEGY**—which determines which downstream model handles the request.

| Tier | Target Model | Use Case |
|------|-------------|----------|
| CHAT | Qwen 2.5-3B (fast) | Greetings, simple conversation |
| CODE | 14B / Tactician | Scripts, shell, tool lookups, git ops |
| STRATEGY | 32B/35B / Strategist | Architecture, multi-file, Ansible |

### Classification Logic (Ordered)

The `classify_tier()` function uses a cascading decision chain:

1. **Explicit mentions** — `@router`, `@3b` → CHAT; `@14b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY
2. **Prompt length** — ≥ 601 characters → STRATEGY
3. **Strategy keyword triggers** — "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" → STRATEGY
4. **Short-prompt heuristic** — ≤ 4 words with no known target identifiers (hostnames like `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, or file extensions `.py`, `.yml`, `.md`, `.json`) → CHAT
5. **Tool keyword triggers** — "hardware", "ram", "status", "scan", "check", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "service", "node", "gpu", etc. → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the **capability gate** determines whether the request is purely reasoning or requires live tool invocation. It returns a structured JSON verdict:

```json
{"intent": "REASONING" | "ACTION_AVAILABLE" | "ACTION_MISSING",
 "matched_tools": ["tool_name"],
 "mutating": bool,
 "missing_capability": "short phrase or null"}
```

### Intent Categories

- **REASONING** — Conceptual questions, math, standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — The user requests a scan, audit, check, verify, inspect, read, or list of live state AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — The user commands an external action or hardware control that no registered tool can perform.

### How It Works

1. **Fast-path shortcuts** — Hard-coded checks for `curate_wiki` (triggered by "curate the wiki", "discover wiki", etc.) and `create_tool` (triggered by "make a tool", "build a tool", etc.) bypass the LLM entirely.
2. **Candidate selection** — `_top_candidates()` scores all tools in `REGISTRY` against the prompt using stem-matching (5-char prefixes), weighting name matches 3× and description matches 2×. Top 8 candidates are selected.
3. **LLM classification** — The prompt and candidate tool list are sent to the router model (fetched from `{ROUTER_URL}/models`, defaulting to `qwen2.5-3b-instruct`). The model returns strict JSON.
4. **Mutating flag** — Set to `true` only if the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's token window without losing critical context.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 3` (a fast heuristic avoiding a tokenizer dependency).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 32% of the context limit to history. It first inserts a rolling summary (if available), then packs recent messages in reverse chronological order until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` to produce a merged bullet summary under 180 words. This summary is stored in the thread and reused in future turns.

The global `CTX_LIMIT` is set via the `CTX_LIMIT` environment variable (default: **8192 tokens**).

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the vector store grounded in canonical Git files.

### Data Flow

1. **Source collection** — Scans `~/homelab-iac` and `~/lab-runner` for `.md`, `.yaml`, `.yml`, and `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
2. **Change detection** — Each file's SHA-256 hash (first 16 chars) is compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed.
3. **Batch upsert** — Changed documents are sent in batches of 15 to `{RAG_URL}/index` via POST. The first batch includes `reset: true` if a full rebuild is requested.
4. **Cache update** — After successful upsert, the hash cache is rewritten.

### Node Resolution

`_rag_node_label()` resolves the RAG host's IP to a human-readable hostname by cross-referencing `~/lab-runner/inventory.json`.

---

## 5. Wiring in `web.py`

The FastAPI application (`web.py`) orchestrates all four subsystems:

- **Imports**: `classify_tier` from `router_triage`, `evaluate_capability_gate` from `capability_gate`, `pack_history_for_ctx` and `compact_overflow_summary` from `history_budget`.
- **Request flow**: Incoming `/api/chat` requests are triaged → capability-gated → history-packed → sent to the appropriate model via the OpenAI-compatible client pointed at `API_URL`.
- **Tool registry**: `REGISTRY` from `tools` is the single source of truth for available tools. `build_system_prompt()` injects tool descriptions into the system message.
- **Thread storage**: Chat threads are persisted to `chat_threads.json` with a `.bak` fallback, protected by a `threading.RLock`.
- **Async tasks**: Long-running tool executions are tracked in a `TASKS` dict; clients poll `/api/tasks/{task_id}` for completion.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:37 PM EST.*
