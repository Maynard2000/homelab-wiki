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
5. **Tool keyword triggers** — "hardware", "ram", "scan", "check", "status", "health", "restart", "deploy", "git", "service", "gpu", "wiki", "rag", "log", etc. → CODE
6. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6`, `temperature: 0.0`. Parses the response for the first matching tier keyword.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the capability gate determines whether the request requires live tool execution and whether matching tools exist.

### Intent Classification

The gate classifies every prompt into one of three intents:

- **REASONING** — Purely conceptual questions needing no live cluster data, repo scan, or file lookup.
- **ACTION_AVAILABLE** — Request to scan, audit, check, inspect, or read live state AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an external action no tool can perform.

### Tool Candidate Selection (`_top_candidates`)

Before the LLM gate call, a lightweight scoring function selects the top 8 candidate tools from `REGISTRY`:

- Extracts meaningful words (≥ 3 chars, stop-word filtered) from the prompt and prior context.
- Stems words to 5 characters for fuzzy matching.
- Scores each tool's name and description against current-context stems (weight 3 for name match, 2 for description) and context stems (weight 1).
- Returns the top-k scored tools with truncated descriptions.

### Mutation Detection

The gate also detects **mutating** intent—any request to write, save, edit, restart, deploy, create, delete, or commit. Recent commits added inheritance of prior user intent and tools on mutation confirmation turns, meaning if the assistant previously offered a mutation ("Ready to execute this task. Please confirm"), a follow-up "yes" or "confirm" correctly inherits the pending tool context.

### Special Case: Tool Creation

If `create_tool` is in the registry and the user says "make a tool" / "build a tool" / "scaffold a tool" (or confirms a prior offer), the gate short-circuits to `ACTION_AVAILABLE` with `mutating: True`.

---

## 3. Context Budget Manager (`history_budget.py`)

This module ensures conversation history fits within the active context window without exceeding token limits.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 4` (minimum 1).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 35% of the context limit to history. Starts with any prior conversation summary, then packs recent messages (newest-first) until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` to merge into a concise bullet summary (under 180 words), preserving key technical decisions, hostnames, file paths, and outcomes.

### Context Limits

The default `CTX_LIMIT` is **8192 tokens** (configurable via environment variable). Recent commits route heavy tasks to `agx-orin` with a **65K context** window and skip tools on policy questions. Audit/scan tasks also route to the 65K context with capped tool output size.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the Qdrant vector store synchronized with canonical Git repositories.

### Data Flow

1. **Source collection** — Scans `~/homelab-iac` and `~/lab-runner` for `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
2. **Hash-based diffing** — Computes SHA-256 (first 16 chars) of each file's content. Compares against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are queued for indexing.
3. **Batch upsert** — Sends changed documents in batches of 15 to the Qdrant `/index` endpoint via `RAG_URL`. First batch includes `reset: true` if a full rebuild is requested.
4. **Cache update** — Writes new hashes to disk after successful sync.

### Node Resolution

The `_rag_node_label()` function resolves the RAG host's human-readable name by cross-referencing `RAG_URL`'s hostname against `~/lab-runner/inventory.json`, producing labels like `hostname (IP)`.

---

## 5. Wiring in `web.py`

All subsystems are imported and orchestrated in the main FastAPI application:

- `classify_tier` routes the prompt to the correct model tier.
- `evaluate_capability_gate` determines tool availability and mutation flags.
- `pack_history_for_ctx` and `compact_overflow_summary` manage conversation memory.
- `sync_rag` is registered as a tool in `REGISTRY` for on-demand knowledge refresh.
- The `CTX_LIMIT` environment variable (default `8192`) controls the global context budget.
- Thread state is persisted to `chat_threads.json` with a `.bak` fallback, protected by a `threading.RLock`.
- The OpenAI client connects to `API_URL` with a 90-second timeout, serving as the unified interface to all model backends.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:24 AM EST.*
