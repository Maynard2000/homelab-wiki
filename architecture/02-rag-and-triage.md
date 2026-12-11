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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "service", "node", "gpu", "output", "list" → CODE
6. **LLM fallback** — Sends the first 500 chars to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` (max 6 tokens, temp 0.0, timeout 2.5s). Parses the response for CHAT/CODE/STRATEGY.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the **capability gate** determines whether the request can be fulfilled with available tools or requires pure reasoning. It returns a structured JSON verdict:

| Intent | Meaning |
|--------|---------|
| `REASONING` | No live data needed — pure conceptual/math/coding help |
| `ACTION_AVAILABLE` | Tool exists in registry to fulfill the request |
| `ACTION_MISSING` | User wants something no tool can do |

### How It Works

- **`_top_candidates(prompt, context, k=8)`** — Scores every tool in `REGISTRY` against the prompt and conversation context using stem-matching (5-char prefixes). Returns the top-k most relevant tool names and descriptions.
- **`evaluate_capability_gate(prompt, prev_assistant, prev_user)`** — Orchestrates the full gate:
  - **Fast-path shortcuts**: Detects `create_tool` cues ("make a tool", "scaffold a tool") or confirmation patterns ("yes", "confirm", "go ahead") when the assistant previously offered to create a tool.
  - **Mutating detection**: Sets `mutating: true` only if the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.
  - **LLM classification**: Sends the prompt plus candidate tools to the router model with a strict JSON output schema. The model returns `intent`, `matched_tools`, `mutating`, and `missing_capability`.
- **Router model discovery**: `_get_router_model()` queries `ROUTER_URL/models` to find the active model ID, falling back to `qwen2.5-3b-instruct`.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's token window.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 4` (minimum 1).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates **35% of the context limit** to conversation history. Starts with the thread summary (if any), then packs recent messages in reverse chronological order until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages fall outside the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` (max 260 tokens, temp 0.1) to produce a merged bullet summary under 180 words. This summary is prepended to future context packs.

The context limit itself is set via the `CTX_LIMIT` environment variable (default **8192 tokens**) in `web.py`.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps Raphael's knowledge base current by incrementally syncing canonical Git repositories into a **Qdrant** vector store.

### Data Flow

1. **Source collection** — Scans `~/homelab-iac` and `~/lab-runner` for `.md`, `.yaml`, `.yml`, `.py` files. Skips `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`, and specific files like `inventory.json` and `static/sw.js`.
2. **Change detection** — Computes SHA-256 hashes (first 16 chars) of each file's content. Compares against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are queued for indexing.
3. **Batch upsert** — Sends changed documents in batches of 15 to `RAG_URL/index` via POST. The first batch includes `reset: true` if a full reset was requested.
4. **Cache update** — Writes the new hash map back to disk after successful sync.

### Configuration

- **`RAG_URL`** — Set in `config.py`, points to the Qdrant indexing endpoint.
- **Node label** — `_rag_node_label()` resolves the RAG host's hostname from `~/lab-runner/inventory.json` for human-readable output.

---

## 5. Wiring in `web.py`

All four subsystems are imported and orchestrated in the main FastAPI application:

```python
from router_triage import classify_tier
from capability_gate import evaluate_capability_gate
from history_budget import pack_history_for_ctx, compact_overflow_summary
```

- **`CTX_LIMIT`** — Read from env, defaults to 8192.
- **`ROUTER_URL`** — The OpenAI-compatible endpoint for the 3B triage/gate model.
- **`API_URL`** — The main inference endpoint for the selected tier model.
- **Thread storage** — Chat threads are persisted to `chat_threads.json` with a `.bak` fallback, protected by `THREADS_LOCK`.
- **Tool registry** — `REGISTRY` from `tools.py` is the single source of truth for all available tools, consumed by both the capability gate and the system prompt builder.

---

## Summary Table

| Component | File | Key Output |
|-----------

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:56 PM EST.*
