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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "service", "node", "gpu", "display", "result", "detail", "show", "output", "list" → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the capability gate determines whether the request requires live cluster tools and whether those tools are available. It returns a structured JSON verdict:

- **REASONING** — Purely conceptual; no live data needed.
- **ACTION_AVAILABLE** — User wants live cluster state AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

### How It Works

1. **Tool candidate scoring** — `_top_candidates()` performs stem-based keyword matching against the tool registry (`REGISTRY`), scoring each tool's name and description against the prompt and prior context. Top 8 candidates are selected.
2. **LLM classification** — The prompt and candidate tool list are sent to the router model (auto-detected from `/models` endpoint, fallback `qwen2.5-3b-instruct`) with a strict JSON-output system prompt.
3. **Short-circuit rules** — Before the LLM call, the gate checks for `create_tool` cues ("make a tool", "build a tool", etc.) and confirmation patterns from prior assistant messages, bypassing the LLM for known mutating workflows.
4. **Mutating flag** — Set to `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

---

## 3. Context Budget Manager (`history_budget.py`)

This module ensures conversation history fits within the model's context window without silently dropping context.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 4` (minimum 1).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 35% of the context limit to history. It first includes any stored conversation summary, then packs recent messages (newest-first) until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages fall outside the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` to merge into a concise bullet summary (≤ 180 words), preserving key technical decisions, hostnames, file paths, and outcomes.

The context limit itself is configurable via the `CTX_LIMIT` environment variable (default: **8192 tokens**).

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG sync tool incrementally updates a **Qdrant** vector index from two canonical Git repositories:

- **`homelab-iac`** — Infrastructure-as-code (Ansible, YAML, configs)
- **`lab-runner`** — Raphael's application code and docs

### Pipeline Flow

1. **Collect** — Walks both repos for `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
2. **Diff** — Computes SHA-256 hashes (first 16 chars) of each file's content and compares against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed files are queued for re-indexing.
3. **Upsert** — Sends changed documents in batches of 15 to the Qdrant `/index` endpoint (URL from `config.RAG_URL`). The first batch includes a `reset` flag if a full rebuild is requested.
4. **Persist** — Writes the new hash cache to disk for the next incremental run.

---

## 5. Wiring & Data Flow

All four subsystems are imported and orchestrated in **`web.py`** (the FastAPI application):

```
User Prompt → classify_tier() → evaluate_capability_gate()
    → pack_history_for_ctx() → Model Inference (via OpenAI client)
    → Response + optional tool execution
```

- **`web.py`** imports `classify_tier` from `router_triage`, `evaluate_capability_gate` from `capability_gate`, and `pack_history_for_ctx` / `compact_overflow_summary` from `history_budget`.
- The OpenAI client points to `API_URL` (the router's OpenAI-compatible endpoint) with a 90-second timeout.
- Chat threads are persisted to `chat_threads.json` (path configurable via `THREADS_STORE_PATH`), with a `.bak` fallback for resilience.
- The `sync_rag` tool is registered in the tool registry and can be invoked by the agent or on a schedule to keep the knowledge base fresh.
- A **watchdog** (`start_watchdog`) monitors task heartbeats with a 180-second hang threshold, integrated with the ticket engine for autonomous root-cause investigation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:00 AM EST.*
