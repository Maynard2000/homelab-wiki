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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "restart", "deploy", "git", "service", "node", "gpu", "rag", "wiki", "log", etc. → CODE
6. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6`, `temperature: 0.0`. Parses the single-word response.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the capability gate determines whether the request needs live tool execution and whether the required tools exist.

### Three Intent Classifications

- **REASONING** — General concepts, math, coding help, or chat needing no live cluster data, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — Needs live cluster state, files, wiki, memory, web, or past chat history search AND a tool in `CANDIDATE_TOOLS` matches.
- **ACTION_MISSING** — Needs an external action that no registered tool can perform.

### How It Works

1. **`create_tool` fast-path** — If the user says "make a tool", "create a tool", "build a tool", etc., and `create_tool` exists in the `REGISTRY`, the gate immediately returns `ACTION_AVAILABLE` with `matched_tools: ["create_tool"]` and `mutating: True`. It also handles confirmation cues ("yes", "confirm", "go ahead") when the previous assistant message offered tool creation.
2. **Candidate tool selection** — `_top_candidates()` scores all tools in `REGISTRY` against the prompt and context using stem-matching (5-char prefixes). Current-prompt word matches score 3× (name) or 2× (description); context-only matches score 1×. Top 6 candidates are returned.
3. **LLM classification** — The gate prompt is sent to the router model (discovered via `/models` endpoint, defaulting to `qwen2.5-3b-instruct`). The LLM returns strict JSON with `intent`, `matched_tools`, `mutating`, and `missing_capability`.
4. **Coding cue bypass** — Prompts containing coding-specific cues ("how would i", "write code", "bare metal", "arduino", "esp32", etc.) are short-circuited to REASONING to avoid unnecessary tool lookups.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's token window.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 4` (minimum 1).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 35% of `active_ctx_limit` to history. Packs the thread summary first (as a system message), then fills backwards from the most recent messages until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages (truncated to 400 chars each) are sent to `qwen2.5-3b-instruct` with a prompt to merge key technical decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words.

The global `CTX_LIMIT` is set via environment variable (default **8192 tokens**) in `web.py`.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the vector database grounded in canonical Git files.

### Deployment

The Qdrant vector database runs as a Docker container on **`agx-orin`** (`192.168.1.183`), deployed via the Ansible playbook `deploy-orin-rag.yml`:

- **Qdrant port**: `6333`
- **RAG API port**: `8002`
- **Storage root**: `/opt/raphael-rag/qdrant_storage` (local NVMe)
- **Container name**: `raphael-qdrant`

### Sync Logic

1. **Document collection** — `_collect_repo_docs()` walks `~/homelab-iac` and `~/lab-runner`, collecting files with extensions `.md`, `.yaml`, `.yml`, `.py`. Skips `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
2. **Incremental hashing** — Each document's SHA-256 hash (first 16 chars) is compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed.
3. **Batch upsert** — Changed documents are sent in batches of 15 to the RAG server's `/index` endpoint via POST. The `reset` flag clears the collection on the first batch if a full rebuild is requested.
4. **Result reporting** — Returns a summary with the node label (resolved from `inventory.json`), number of updated docs, chunks upserted, and unchanged count.

---

## 5. Wiring & Data Flow

All four subsystems are imported and orchestrated in `web.py` (the FastAPI application):

```
User Prompt
  → classify_tier()          # router_triage.py → CHAT/CODE/STRATEGY
  → evaluate_capability_gate()  # capability_gate.py → REASONING/ACTION_AVAILABLE/ACTION_MISSING
  → pack_history_for_ctx()   # history_budget.py → trimmed message list
  → [RAG retrieval if needed]  # sync_rag.py keeps Qdrant fresh
  → Model inference (

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:24 PM EST.*
