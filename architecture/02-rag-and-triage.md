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
4. **Short-prompt heuristic** — ≤ 4 words with no known target identifiers (hostnames like `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `pi4-worker-01`, `cluster`, or file extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`) → CHAT
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "restart", "deploy", "git", "service", "node", "gpu", "rag", "wiki", "log", etc. → CODE
6. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6`, `temperature: 0.0`. Parses the response for CHAT/CODE/STRATEGY.
7. **Default** — Falls back to STRATEGY if strategy triggers match, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the capability gate determines whether the request needs live tool execution and whether the required tools exist.

### Intent Classification

The gate classifies each prompt into one of three intents:

- **REASONING** — General concepts, math, coding help, or chat needing no live cluster data.
- **ACTION_AVAILABLE** — Needs live state/files/wiki/memory AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — Needs an external action no registered tool can perform.

### Key Logic Paths

- **`create_tool` detection** — If the user says "make a tool", "create a tool", "build a tool", etc., or confirms a prior offer (`"via create_tool if you confirm"` in previous assistant message), the gate returns `ACTION_AVAILABLE` with `matched_tools: ["create_tool"]` and `mutating: True`.
- **Coding cues** — Phrases like "how would I", "bare metal", "arduino", "esp32", "register", "pwm", "uart", "spi", "i2c" are detected for embedded/hardware coding context.
- **Candidate scoring** — `_top_candidates()` scores all tools in `REGISTRY` against prompt and context words (with stop-word filtering and stem matching), returning the top 6 candidates for the LLM gate prompt.
- **Router model discovery** — `_get_router_model()` queries `ROUTER_URL/models` to discover the active model ID, defaulting to `qwen2.5-3b-instruct`.

---

## 3. Context Budget Manager (`history_budget.py`)

This module keeps conversation history within the model's context window.

### Packing Strategy

`pack_history_for_ctx()` allocates **35% of the active context limit** to history:

1. Prepends a system message with the thread's rolling summary (if any).
2. Walks messages in reverse chronological order, packing them until the budget is exhausted.
3. Returns the packed message list ready for injection into the LLM prompt.

### Overflow Compaction

`compact_overflow_summary()` handles messages that fall outside the active window:

- Takes the last 8 overflow messages (truncated to 400 chars each).
- Sends them to `qwen2.5-3b-instruct` with a prompt to merge key technical decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words.
- Uses `max_tokens: 260`, `temperature: 0.1`.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline incrementally syncs canonical Git repositories into a Qdrant vector database.

### Data Flow

1. **Collection** — `_collect_repo_docs()` scans `~/homelab-iac` and `~/lab-runner` for `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
2. **Hash-based diffing** — Each file's SHA-256 digest (first 16 chars) is compared against `~/.cache/raphael_rag_hashes.json`. Only changed files are queued for indexing.
3. **Batch upsert** — Changed docs are sent in batches of 15 to `RAG_URL/index` via POST. The first batch includes `reset: true` if a full rebuild is requested.
4. **Cache update** — After successful sync, the hash cache is written back.

### Deployment Target

The Qdrant instance runs on **AGX Orin** (`agx-orin`) at port `6333`, deployed via the Ansible playbook `deploy-orin-rag.yml`. The RAG API server listens on port `8002`. Storage lives on local NVMe at `/opt/raphael-rag/qdrant_storage`.

---

## 5. Wiring in `web.py`

The FastAPI application (`web.py`) orchestrates all four subsystems:

- **Imports** — `classify_tier` from `router_triage`, `evaluate_capability_gate` from `capability_gate`, `pack_history_for_ctx` and `compact_overflow_summary` from `history_budget`.
- **Context limit** — Controlled by `CTX_LIMIT` env var (default `8192`).
- **Thread store** — Persisted to `chat_threads.json` with a `.bak` fallback, protected by `threading.RLock`.
- **LLM client** — OpenAI-compatible client pointed at `API_URL` with 90s timeout.
- **Request flow** — `ChatReq` accepts `prompt`, `thread_id`, `target_node` (default `"auto"`), and `mode` (default `"agent"`). The `/api/chat` endpoint runs triage → capability gate → context packing → LLM call → tool execution (if needed) → response.

### Key Ports & Endpoints

| Component | Port | Role |
|-----------|------|------|
| Raphael Web (`web.py`) | 8090 | Main API server |
| Router (vLLM) | via `ROUTER_URL` | Tier triage + small model |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:42 PM EST.*
