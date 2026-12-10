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
4. **Short-prompt heuristic** — ≤ 4 words with no known target identifiers (hostnames like `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `pi4-worker-01`, `cluster`, or file extensions `.py`, `.yml`, `.md`, `.json`) → CHAT
5. **Tool keyword triggers** — "hardware", "ram", "status", "scan", "check", "restart", "deploy", "git", "wiki", "log", "service", "node", "gpu", etc. → CODE
6. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens=6`, `temperature=0.0`. Parses the single-word response.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the **capability gate** determines whether the request requires live tool execution and whether the necessary tools exist. It returns a structured JSON verdict:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Pure conceptual/math/coding help — no live cluster data needed |
| `ACTION_AVAILABLE` | Request needs live data AND a matching tool exists |
| `ACTION_MISSING` | Request needs an action no tool can perform |

### How It Works

- **`_get_router_model()`** — Queries `ROUTER_URL/models` to discover the active model ID (falls back to `qwen2.5-3b-instruct`).
- **`_top_candidates(prompt, context, k=8)`** — Scores all tools in `REGISTRY` against the prompt using stem-matching (5-char prefixes). Current-prompt words score 3× in name / 2× in description; context words score 1×. Returns top-8 candidates.
- **`evaluate_capability_gate(prompt, prev_assistant)`** — The main entry point:
  - **Mutation detection** — Checks for explicit write/deploy/restart/delete cues and mutating tools (`remember_fact`, `git_sync`, `wiki_write`, `restart_service`, `create_tool`, etc.).
  - **Create-tool confirmation flow** — If the previous assistant message offered `create_tool` and the user confirms ("yes", "go ahead", "proceed"), it returns `ACTION_AVAILABLE` with `mutating: True`.
  - **LLM classification** — Sends the prompt + candidate tool list to the router model with a strict JSON schema prompt, asking for `intent`, `matched_tools`, `mutating`, and `missing_capability`.

The gate's output drives whether `web.py` enters tool-execution mode or returns a direct reasoning response.

---

## 3. Context Budget Manager (`history_budget.py`)

Long conversations can exceed model context windows. The budget manager packs thread history into the available token space.

- **`est_tokens(text)`** — Estimates tokens as `len(text) // 4` (minimum 1).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates **35%** of the active context limit to history. Starts with any existing thread summary, then walks messages in reverse (most recent first), packing until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` to merge into a concise bullet summary (≤ 180 words), preserving key technical decisions, hostnames, and file paths.

The `CTX_LIMIT` environment variable (default `8192`) sets the base context window. Per recent commits, heavy tasks (audit/scan) route to `agx-orin` with a **65K context** window.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps a Qdrant vector store synchronized with canonical Git repositories.

### Data Flow

1. **Collect** — Scans `~/homelab-iac` and `~/lab-runner` for `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
2. **Diff** — Computes SHA-256 hashes (first 16 chars) per file, compares against `~/.cache/raphael_rag_hashes.json`. Only changed files are re-indexed.
3. **Upsert** — Sends changed docs in batches of 15 to `RAG_URL/index` via POST. Supports `reset=True` for full rebuilds.
4. **Persist** — Writes updated hash cache to disk.

### Key Config

| Parameter | Value |
|-----------|-------|
| Allowed extensions | `.md`, `.yaml`, `.yml`, `.py` |
| Batch size | 15 docs per request |
| Hash cache path | `~/.cache/raphael_rag_hashes.json` |
| Index endpoint | `{RAG_URL}/index` |

---

## 5. Wiring in `web.py`

All four subsystems converge in the FastAPI application (`web.py`):

- **Imports**: `classify_tier` from `router_triage`, `evaluate_capability_gate` from `capability_gate`, `pack_history_for_ctx` and `compact_overflow_summary` from `history_budget`.
- **Request flow**: Incoming `ChatReq` → `classify_tier()` assigns tier → `evaluate_capability_gate()` checks tool availability → `pack_history_for_ctx()` builds the message array within budget → request dispatched to the appropriate model endpoint.
- **Tool registry**: `REGISTRY` from `tools.py` is shared between the capability gate (for candidate scoring) and the tool execution loop.
- **Thread storage**: Chat threads persist to `chat_threads.json` (configurable via `THREADS_STORE_PATH`), with a `.bak` fallback for corruption recovery.
- **Async tasks**: Long-running tool executions are tracked in the `TASKS` dict, with status polled via `/api/tasks/{task_id}`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:14 AM EST.*
