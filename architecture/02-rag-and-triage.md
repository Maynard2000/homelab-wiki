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
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The model returns a single word.
7. **Default** — If the LLM call fails, falls back to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the capability gate determines whether the request needs **live tool execution** and whether the required tools are available.

### Three Intent Classifications

- **REASONING** — General concepts, math, coding help, or chat needing no live cluster data, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — Needs live cluster state, files, wiki, memory, web, or past chat history search AND a tool in `CANDIDATE_TOOLS` matches.
- **ACTION_MISSING** — Needs an external action that no registered tool can perform.

### How It Works

1. **`create_tool` fast-path** — If the user says "make a tool", "create a tool", "build a tool", etc., or confirms a previously offered tool creation ("yes", "confirm", "go ahead"), the gate immediately returns `ACTION_AVAILABLE` with `create_tool` matched and `mutating: True`.
2. **Coding-cue bypass** — Prompts matching embedded/hardware coding cues ("bare metal", "arduino", "esp32", "pwm", "uart", "spi", "i2c", "register", etc.) are routed to REASONING.
3. **Candidate scoring** — The `_top_candidates()` function scores every tool in `REGISTRY` against the prompt and context using stemmed keyword matching (current-prompt words weighted 3× for name matches, 2× for description matches; context words weighted 1×). The top 6 candidates are returned.
4. **LLM classification** — The gate prompt is sent to the router model (auto-detected from `/models` endpoint, defaulting to `qwen2.5-3b-instruct`) which returns strict JSON with `intent`, `matched_tools`, `mutating`, and `missing_capability`.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's token window.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 4` (minimum 1).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 35% of the context limit to history. It first inserts the thread's rolling summary (if any), then packs recent messages in reverse chronological order until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages (truncated to 400 chars each) are sent to `qwen2.5-3b-instruct` with a prompt to merge key technical decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words.

The global `CTX_LIMIT` is set via environment variable (default **8192 tokens**) in `web.py`.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the Qdrant vector database on AGX Orin synchronized with canonical Git repositories.

### Data Flow

1. **Document collection** — `_collect_repo_docs()` walks `~/homelab-iac` and `~/lab-runner`, collecting `.md`, `.yaml`, `.yml`, and `.py` files while skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
2. **Change detection** — Each file's SHA-256 hash (first 16 chars) is compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are queued for indexing.
3. **Batch upsert** — Changed documents are sent in batches of 15 to the Qdrant RAG server's `/index` endpoint (port **8002** on `agx-orin`). The first batch includes `reset: true` if a full rebuild is requested.
4. **Cache update** — After successful sync, the hash cache is rewritten with the new state.

### Deployment

The RAG stack is deployed via the Ansible playbook `deploy-orin-rag.yml` on `agx-orin` (`192.168.1.118` is `z170n`; AGX Orin hosts the RAG services):

- **Qdrant** runs as a Docker container (`raphael-qdrant`) on port **6333** with persistent storage at `/opt/raphael-rag/qdrant_storage`.
- **RAG API** listens on port **8002** for indexing and search requests.

---

## 5. Wiring It All Together (`web.py`)

The FastAPI application in `web.py` orchestrates the full pipeline:

1. **Incoming request** → `classify_tier()` assigns tier
2. **Tier routing** → Request forwarded to appropriate model endpoint via the OpenAI-compatible client (`API_URL`)
3. **Capability gate** → `evaluate_capability_gate()` determines if tools are needed
4. **Tool execution** → If `ACTION_AVAILABLE`, matched tools from `REGISTRY` are invoked
5. **Context packing** → `pack_history_for

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:31 PM EST.*
