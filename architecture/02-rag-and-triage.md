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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "service", "node", "gpu", "display", "result", "detail", "show", "output", "list" → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens=6`, `temperature=0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.
7. **Hard default** — If the LLM call fails or returns no tier word, the function falls back to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the **capability gate** determines whether the request can actually be fulfilled with available tools. It classifies intent into one of three categories:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Purely conceptual—no live cluster data needed |
| `ACTION_AVAILABLE` | Requires live data AND a matching tool exists |
| `ACTION_MISSING` | Requires an action no tool can perform |

### How It Works

- **`_top_candidates(prompt, context, k=8)`** — Performs a lightweight stem-based keyword match against the tool `REGISTRY`. It extracts meaningful words (≥3 chars, stop-word filtered) from the prompt and optional context, stems them to 5 characters, then scores each registered tool by how many stems appear in the tool's name (weight 3) or description (weight 2). Returns the top-k `(name, description)` pairs.

- **`evaluate_capability_gate(prompt, prev_assistant, prev_user)`** — The main entry point. It first checks for **tool creation flows**: if the user says "create a tool" / "build a tool" / "new tool" (or confirms a prior offer containing "via create_tool if you confirm"), it short-circuits to `ACTION_AVAILABLE` with `create_tool` matched and `mutating=True`. It also detects mutation confirmations ("ready to execute this task. please confirm" in prior assistant message). For all other prompts, it sends the candidate tool list to the router model via a structured JSON prompt (`GATE_PROMPT`) and parses the response for intent, matched tools, mutating flag, and missing capability.

- **`_get_router_model()`** — Lazily fetches the first available model ID from `{ROUTER_URL}/models`, defaulting to `qwen2.5-3b-instruct`.

---

## 3. Context Budget Manager (`history_budget.py`)

This module ensures conversation history fits within the active model's context window.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 3` (minimum 1). A fast heuristic avoiding tokenizer overhead.

- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates **32% of `active_ctx_limit`** as the history budget. It first inserts the `rolling_summary` (or `summary`) as a system message, then walks messages in reverse chronological order, packing them until the budget is exhausted. Returns a packed message list ready for the LLM call.

- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages are dropped from the active window, this function merges them into the rolling summary. It takes the last 8 overflow messages (truncated to 400 chars each), sends them to `qwen2.5-3b-instruct` with a prompt to produce a concise bullet summary under 180 words (`max_tokens=260`, `temperature=0.1`). The result replaces the old summary.

### Recent Changes (from commits)

- **KV-cache system prefix preservation** — The system prompt prefix is kept stable across turns so the KV cache remains valid.
- **Async compaction** — `compact_overflow_summary` runs asynchronously to avoid blocking the response path.
- **Dynamic `max_tokens` clamping** — For 8K context models, `max_tokens` is clamped dynamically to prevent overflow.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the Qdrant vector store in sync with canonical Git repositories.

### Data Flow

1. **Source collection** — `_collect_repo_docs()` walks two repos: `~/homelab-iac` and `~/lab-runner`. It includes only `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` directories. It also excludes `inventory.json` and `static/sw.js`.

2. **Change detection** — Each file's content is SHA-256 hashed (first 16 hex chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only files whose hash changed are re-indexed (incremental sync).

3. **Batch upsert** — Changed documents are sent in batches of 15 to `{RAG_URL}/index` via POST. The first batch includes `reset=True` if a full rebuild was requested. The response reports the number of chunks upserted.

4. **Node labeling** — `_rag_node_label()` resolves the RAG host's IP against `~/lab-runner/inventory.json` to produce a human-readable `hostname (IP)` label in the output message.

---

## 5. Wiring & Integration

All four subsystems are imported and orchestrated in **`web.py`** (the FastAPI application):

```
from router_triage import classify_tier
from capability_gate

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:08 PM EST.*
