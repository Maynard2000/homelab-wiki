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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "temp", "uptime", "search", "rag", "wiki", "log", "restart", "deploy", "git", "service", "node", "gpu", "show", "list" → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The model replies with a single tier word.
7. **Final fallback** — If the LLM call fails or returns an unparseable response, the function defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier triage, the **capability gate** determines whether the request requires live tool execution and whether the required tools actually exist in the current registry.

### Three Intent Classifications

| Intent | Meaning |
|--------|---------|
| REASONING | No live data needed—pure knowledge/math/chat |
| ACTION_AVAILABLE | Needs live cluster/file/wiki data AND a matching tool exists |
| ACTION_MISSING | User wants an action no registered tool can perform |

### How It Works

- **`_top_candidates(prompt, context, k=8)`** — Performs a lightweight stem-based keyword match against the tool `REGISTRY`. It extracts meaningful words (length ≥ 3, stop-word filtered) from the prompt and optional context, scores each tool by name/description overlap, and returns the top 8 candidates.
- **`evaluate_capability_gate(prompt, prev_assistant)`** — Orchestrates the gate:
  - **Fast-path for `create_tool`**: If the user says "make a tool" / "create a tool" (or confirms a prior offer), it short-circuits to `ACTION_AVAILABLE` with `mutating: True`.
  - **Coding cue detection**: Phrases like "how would I", "bare metal", "arduino", "esp32" are detected and routed appropriately.
  - **LLM classification**: A structured prompt (`GATE_PROMPT`) is sent to the router model requesting strict JSON output with `intent`, `matched_tools`, `mutating` flag, and `missing_capability`.
- **`_get_router_model()`** — Dynamically discovers the active model ID from the router's `/models` endpoint, caching the result. Falls back to `qwen2.5-3b-instruct`.

The `mutating` flag is set `True` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit—triggering an approval workflow before execution.

---

## 3. Context Budget Manager (`history_budget.py`)

Long chat threads can exceed the model's context window. The budget manager packs conversation history into a token-efficient payload.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 4` (minimum 1).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates **35% of the active context limit** to history. It:
  1. Prepends the thread's `summary` (if any) as a system message.
  2. Walks messages in reverse (most recent first), accumulating token costs until the budget is exhausted.
  3. Returns the packed message list in chronological order.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages are dropped from the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` with a prompt to merge key technical decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words (`max_tokens: 260`, `temperature: 0.1`).

### Wiring in `web.py`

The global `CTX_LIMIT` defaults to **8192** tokens (configurable via env var). The `MAX_HISTORY` constant caps stored messages at **16** per thread. Thread state is persisted to `chat_threads.json` with a `.bak` fallback and protected by a `threading.RLock`.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps a **Qdrant** vector store synchronized with canonical Git repositories.

### Data Flow

1. **Source collection** — Scans `~/homelab-iac` and `~/lab-runner` for files with extensions `.md`, `.yaml`, `.yml`, `.py`, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
2. **Change detection** — Computes a SHA-256 hash (first 16 chars) of each file's content. Compares against a persistent cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are queued for re-indexing.
3. **Batch upsert** — Sends changed documents to the Qdrant instance's `/index` endpoint in batches of **15**, with a 30-second timeout per batch.
4. **Cache update** — Writes the new hash map back to disk after successful sync.

### Node Resolution

The `_rag_node_label()` function resolves the RAG host's IP against `~/lab-runner/inventory.json` to produce a human-readable `hostname (IP)` label for sync status messages.

---

## 5. End-to-End Request Flow

```
User Prompt
    │
    ▼
classify_tier()  ──► CHAT / CODE / STRATEGY
    │
    ▼
evaluate_capability_gate()  ──► REASONING / ACTION_AVAILABLE / ACTION_MISSING
    │
    ▼
pack_history

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:43 PM EST.*
