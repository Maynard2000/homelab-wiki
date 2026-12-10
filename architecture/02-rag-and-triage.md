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
4. **Short-prompt heuristic** — ≤ 4 words with no known target identifiers (hostnames like `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, or file extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`) → CHAT
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "restart", "deploy", "git", "service", "node", "gpu", "list", etc. → CODE
6. **LLM fallback** — Sends the first 500 characters to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint (2.5 s timeout, `max_tokens: 6`, `temperature: 0.0`). The model replies with a single word.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the **capability gate** determines whether the request can be fulfilled with available tools or requires pure reasoning. It returns a structured JSON verdict:

| Intent | Meaning |
|--------|---------|
| `REASONING` | No live cluster data needed—pure conceptual/math/coding help |
| `ACTION_AVAILABLE` | Request needs live data AND a matching tool exists |
| `ACTION_MISSING` | Request needs an action no registered tool can perform |

### How It Works

- **Tool candidate selection** (`_top_candidates`): Stems of the prompt and prior context are matched against every tool's name and description in `REGISTRY`. Top 8 candidates are scored (name matches weighted 3×, description matches 2×) and passed to the gate prompt.
- **LLM classification**: The gate prompt is sent to the router's model (fetched dynamically from `/models`, defaulting to `qwen2.5-3b-instruct`). The model returns strict JSON with `intent`, `matched_tools`, `mutating` flag, and `missing_capability`.
- **Mutating flag**: Set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.
- **`create_tool` fast-path**: If the prompt contains creation cues ("make a tool", "scaffold a tool", etc.) or the user confirms a prior offer, the gate short-circuits to `ACTION_AVAILABLE` with `mutating: True`—bypassing the LLM call entirely.
- **Confirmation gate for mutating tools**: Recent commits added `reset_sandbox` to the mutating tools confirmation gate, requiring explicit user confirmation before execution.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history never exceeds the model's token window.

### Key Mechanics

- **Budget allocation**: 35% of `CTX_LIMIT` (default 8192 tokens) is reserved for history. The remaining 65% is available for the system prompt, RAG context, and the current turn.
- **Token estimation**: `est_tokens()` uses a simple heuristic—`len(text) // 4`—avoiding expensive tokenizer calls.
- **Packing strategy** (`pack_history_for_ctx`):
  1. A prior conversation **summary** (if present) is inserted first as a system message.
  2. Messages are walked **backwards** from the most recent, accumulating until the budget is exhausted.
  3. Older messages that don't fit are dropped from the active window.
- **Overflow compaction** (`compact_overflow_summary`): When messages fall out of the active window, the last 8 overflow messages (truncated to 400 chars each) are sent to `qwen2.5-3b-instruct` with a prompt to merge key technical decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words. This summary replaces the old messages in subsequent turns.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the vector store grounded in canonical Git files.

### Data Flow

1. **Source collection**: Scans `~/homelab-iac` and `~/lab-runner` for `.md`, `.yaml`, `.yml`, and `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
2. **Incremental hashing**: Each file's SHA-256 digest (first 16 hex chars) is compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are queued for indexing.
3. **Batch upsert**: Changed documents are sent in batches of 15 to the Qdrant `/index` endpoint (`RAG_URL`). The first batch carries `reset: true` when a full rebuild is requested.
4. **Node resolution**: The target RAG node is resolved from `inventory.json` by matching the `RAG_URL` hostname, producing a human-readable label like `hostname (IP)`.

---

## 5. Wiring & Deployment

All four subsystems are imported directly into `web.py` (the FastAPI application):

```
from router_triage import classify_tier
from capability_gate import evaluate_capability_gate
from history_budget import pack_history_for_ctx, compact_overflow_summary
```

- **Request flow**: User prompt → `classify_tier()` → `evaluate_capability_gate()` → `pack_history_for_ctx()` → model inference → response.
- **Router endpoint**: All LLM calls (triage, gate, compaction) go through `ROUTER_URL` (OpenAI-compatible API), using `qwen2.5-3b-instruct` as the fast-path model.
- **Web server**: FastAPI on port **8090** (`RAPHAEL_WEB_PORT`), with the CLI runner (`runner.py`) polling `/api/chat` and `/api/tasks/{task_id}`.
- **Context limit**: Controlled by the `CTX_LIMIT` environment variable (default 8192).
- **Thread storage**: Chat threads persist to

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:08 AM EST.*
