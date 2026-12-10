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
5. **Tool keyword triggers** — "hardware", "ram", "scan", "check", "status", "health", "deploy", "restart", "git", "service", "gpu", "inventory", "rag", "wiki", "log", etc. → CODE
6. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6`, `temperature: 0.0`. Parses the single-word response.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the **capability gate** determines whether the request requires live tool execution and whether the necessary tools exist. It returns a structured intent classification:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Purely conceptual—no live cluster data needed |
| `ACTION_AVAILABLE` | Requires tool execution AND matching tool exists |
| `ACTION_MISSING` | Requires external action but no tool can perform it |

### How It Works

1. **Tool candidate selection** — `_top_candidates()` scores all tools in `REGISTRY` against the prompt using stem-matching (5-char prefixes). Current-prompt words score 2–3×; context words score 1×. Top 8 candidates are returned.
2. **LLM classification** — The prompt and candidate tool list are sent to the router model with a strict JSON output schema. The model returns `intent`, `matched_tools`, `mutating` (bool), and `missing_capability`.
3. **Mutation confirmation gate** — If the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit, the `mutating` flag is set `true`. On confirmation turns (e.g., "yes", "confirm", "go ahead"), the gate inherits the prior user intent and tools from the previous assistant message, preventing re-classification loops.
4. **Create-tool shortcut** — If the prompt contains cues like "make a tool", "create a tool", "scaffold a tool" and `create_tool` exists in the registry, the gate short-circuits to `ACTION_AVAILABLE` with `mutating: True` without an LLM call.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the active model's token limit.

- **Budget allocation** — 35% of `active_ctx_limit` is reserved for history. The remaining 65% is available for system prompt, tool output, and the current response.
- **Packing** — `pack_history_for_ctx()` walks messages in reverse chronological order, accumulating estimated tokens (`len(text) // 4`) until the budget is exhausted. A prior conversation summary is prepended as a system message if one exists.
- **Overflow compaction** — `compact_overflow_summary()` takes messages that fell outside the active window, sends them (last 8, truncated to 400 chars each) to `qwen2.5-3b-instruct`, and merges key decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words. This summary replaces the dropped messages in subsequent turns.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the Qdrant vector store in sync with canonical Git repositories.

### Data Flow

1. **Source collection** — Scans `~/homelab-iac` and `~/lab-runner` for files with extensions `.md`, `.yaml`, `.yml`, `.py`. Skips `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`, and specific files like `inventory.json`.
2. **Change detection** — Each file's SHA-256 hash (first 16 chars) is compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are queued for indexing.
3. **Batch upsert** — Changed documents are sent in batches of 15 to the Qdrant index endpoint (`RAG_URL/index`) via POST. The first batch carries `reset: true` if a full rebuild is requested.
4. **Cache update** — After successful sync, the hash cache is rewritten with the new state.

---

## 5. Wiring in `web.py`

All subsystems converge in the FastAPI application (`web.py`):

- **`CTX_LIMIT`** — Read from environment (default `8192`); passed to the budget manager and used to select the target node's context window (e.g., 65K on `agx-orin` for heavy tasks).
- **Request flow** — Incoming `/api/chat` requests call `classify_tier()` → `evaluate_capability_gate()` → `pack_history_for_ctx()` → model inference → optional tool execution → response.
- **Thread storage** — Conversations persist in `chat_threads.json` with a `.bak` fallback. Max history is 16 messages per thread.
- **Tool registry** — Tools live in `lab-runner/tools/` and are loaded via `REGISTRY`. The `scan_source_directories` tool provides hardware-agnostic code scanning with coverage parsing, symlink detection, and VCS status reporting.
- **Task async pattern** — Long-running requests return a `task_id`; clients poll `/api/tasks/{task_id}` until `done: true`. The `runner.py` CLI client implements this polling loop with 0.4s intervals.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:17 AM EST.*
