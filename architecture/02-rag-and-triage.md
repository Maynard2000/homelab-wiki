# Tier-0 Capability Gate, Context Budget & RAG Pipeline

## Overview

Raphael's request-handling architecture rests on four tightly coupled subsystems: the **tier triage classifier**, the **capability gate**, the **context budget manager**, and an **incremental RAG indexing pipeline**. Together they ensure every user prompt is routed to the right model tier, gated for tool availability, kept within token limits, and grounded in the latest knowledge base. This deep-dive explains what each component does, how it is wired, and how data flows between them.

---

## 1. Tier Triage Classifier (`router_triage.py`)

### What It Does

The triage classifier is the first gate every incoming prompt passes through. It assigns exactly one tier—**CHAT**, **CODE**, or **STRATEGY**—which determines which downstream model handles the request.

| Tier | Target Model | Use Case |
|------|-------------|----------|
| CHAT | Qwen 2.5-3B (fast) | Greetings, acknowledgments, simple conversation |
| CODE | 14B / Tactician | Single-file scripts, shell commands, tool lookups, git ops |
| STRATEGY | 32B/35B / Strategist | Architecture, multi-file surgery, Ansible, root-cause diagnosis |

### Classification Logic (Ordered)

The `classify_tier()` function uses a cascading decision chain:

1. **Explicit mentions** — `@router`, `@3b` → CHAT; `@14b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY
2. **Prompt length** — ≥ 601 characters → STRATEGY (long prompts imply complexity)
3. **Strategy keyword triggers** — "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" → STRATEGY
4. **Short-prompt heuristic** — If the prompt is ≤ 4 words and contains no known target identifiers (hostnames, file extensions), → CHAT
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "restart", "deploy", "git", "rag", "wiki", "log", "service", "node", "gpu", etc. → CODE
6. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. Parses the single-word response.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

### What It Does

After triage, the capability gate determines whether the request can be fulfilled with available tools or should be handled as pure reasoning. It returns a structured JSON verdict:

- **REASONING** — No live cluster data, files, wiki, memory, or history lookup needed.
- **ACTION_AVAILABLE** — Needs external data/action AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — Needs an external action that no registered tool can perform.

It also sets a `mutating` flag (true if the user explicitly asks to write, deploy, restart, delete, commit, etc.) and identifies `matched_tools`.

### How It Works

1. **`create_tool` fast-path** — If the user says "make a tool" / "create a tool" (or confirms a prior offer), the gate immediately returns `ACTION_AVAILABLE` with `create_tool` matched and `mutating: true`.
2. **Coding-cue bypass** — Prompts containing "how would i", "write code", "bare metal", "arduino", "esp32", "explain", "what is", etc. are routed to REASONING without tool lookup.
3. **Candidate scoring (`_top_candidates`)** — Extracts stemmed keywords from the prompt (and optional context), scores each tool in `REGISTRY` by name/description overlap, and returns the top 6 candidates.
4. **LLM classification** — Sends the prompt plus candidate tool list to the router model with a strict JSON schema prompt (`GATE_PROMPT`). The model returns `intent`, `matched_tools`, `mutating`, and `missing_capability`.

The gate queries the router's `/models` endpoint to discover the active model ID, defaulting to `qwen2.5-3b-instruct`.

---

## 3. Context Budget Manager (`history_budget.py`)

### What It Does

Keeps conversation history within the model's context window by packing the most relevant messages into a token budget.

| Parameter | Value |
|-----------|-------|
| Context limit | `CTX_LIMIT` env var (default 8192 tokens) |
| History budget | 35% of context limit |
| Token estimate | `len(text) // 4` |

### How It Works

- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 35% of the context limit to history. First inserts a system message with the thread's prior conversation summary (if any). Then walks messages in reverse chronological order, packing them until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` with a prompt to merge key technical decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words. This summary is persisted on the thread object.

---

## 4. RAG Indexing Pipeline (`sync_rag.py` + `deploy-orin-rag.yml`)

### What It Does

Incrementally indexes canonical Git repositories (`homelab-iac` and `lab-runner`) into a Qdrant vector database, skipping unchanged files via SHA-256 hash caching.

### Deployment

The Ansible playbook `deploy-orin-rag.yml` provisions the RAG stack on the AGX Orin:

| Component | Detail |
|-----------|--------|
| Host | `agx-orin` |
| Root path | `/opt/raphael-rag` |
| Qdrant port | `6333` |
| RAG API port | `8002` |
| Container name | `raphael-qdrant` |
| Storage | Local NVMe (`/opt/raphael-rag/qdrant_storage`) |

The playbook creates directories, then runs a Docker container with `--restart unless-stopped`, mounting the NVMe storage path.

### Sync Logic (`sync_rag.py`)

- **File collection** — Walks `~/homelab-iac` and `~/lab-runner`, collecting `.md`, `.yaml`, `.yml`, `.py` files. Skips `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`, and specific files like `inventory.json`.
- **Hash-based diffing** — Computes SHA-256 (first 16 chars) per file. Compares against `~/.cache/raphael_rag_hashes.json`. Only changed/new files are indexed.
- **Batch upsert** — Sends documents in batches of 15 to the RAG server's `/index` endpoint (`POST` with JSON payload). The server handles embedding and vector insertion.
- **Cache update** — After successful sync, writes the new hash map to disk.

---

## 5. Wiring & Data Flow

The orchestration lives in `web.py` (FastAPI app on port 8090):

1. User prompt arrives at `/api/chat`
2. `classify_tier()` routes to CHAT/CODE/STRATEGY
3. `evaluate_capability_gate()` determines REASONING vs. ACTION_AVAILABLE vs. ACTION_MISSING
4. `pack_history_for_ctx()` assembles the message window within budget
5. If tools are matched, the harness executes them; results

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:27 AM EST.*
