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
4. **Short-prompt heuristic** — If the prompt is ≤ 4 words and contains no known target identifiers (hostnames, file extensions like `.py`, `.yml`, `.md`, `.json`), it defaults to CHAT
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "service", "node", "gpu", "list" → CODE
6. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The model replies with a single tier word.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

### What It Does

After tier triage, the capability gate determines whether the request can actually be fulfilled. It classifies intent into one of three outcomes:

- **REASONING** — No live cluster data, files, wiki, memory, or history lookup needed. Pure knowledge response.
- **ACTION_AVAILABLE** — Needs live data AND a matching tool exists in the `REGISTRY`.
- **ACTION_MISSING** — Needs an external action but no tool can perform it.

### How It Works

The `evaluate_capability_gate()` function:

1. **Create-tool detection** — Checks for cues like "make a tool", "create a tool", "build a tool" or confirmation phrases ("yes", "confirm", "go ahead") when `create_tool` is in the registry and was previously offered. Returns `ACTION_AVAILABLE` with `mutating: True`.
2. **Coding cue detection** — Recognizes embedded-systems and coding keywords ("bare metal", "arduino", "esp32", "pwm", "uart", "spi", "i2c", "register", "adc") and routes to REASONING.
3. **Tool candidate matching** — The `_top_candidates()` function scores every tool in `REGISTRY` against the prompt using stem-matching (first 5 chars of words ≥ 6 chars). Current-prompt words score 3× in tool name, 2× in description; context words score 1×. Top 6 candidates are returned.
4. **Router model query** — Fetches the active model from `{ROUTER_URL}/models` (cached globally) to use for LLM-based intent classification when heuristic matching is insufficient.

The gate returns a structured dict: `{"intent", "matched_tools", "mutating", "missing_capability"}`.

---

## 3. Context Budget Manager (`history_budget.py`)

### What It Does

Keeps conversation history within the model's context window by packing the most relevant messages and summarizing overflow.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 4` (minimum 1).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 35% of the context limit to history. Starts with any existing thread summary, then packs recent messages (newest-first) until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages (truncated to 400 chars each) are sent to `qwen2.5-3b-instruct` with a prompt to merge key technical decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words.

The global `CTX_LIMIT` is set via environment variable (default **8192 tokens**).

---

## 4. RAG Indexing Pipeline

### Deployment

The RAG stack runs on the **AGX Orin** node, deployed via the Ansible playbook `deploy-orin-rag.yml`:

| Component | Port | Storage |
|-----------|------|---------|
| Qdrant vector DB | 6333 | `/opt/raphael-rag/qdrant_storage` (NVMe) |
| RAG API server | 8002 | `/opt/raphael-rag/cache` |

Qdrant runs as a Docker container (`raphael-qdrant`) with `--restart unless-stopped`, mounted to local NVMe for fast vector lookups.

### Incremental Sync (`sync_rag.py`)

The `sync_rag` tool performs incremental indexing:

1. **Collects documents** from two canonical Git repos: `homelab-iac` and `lab-runner`. Only `.md`, `.yaml`, `.yml`, and `.py` files are included. Skips `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
2. **Hash-based change detection** — Each file's SHA-256 digest (first 16 hex chars) is compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed files are re-indexed.
3. **Batch upsert** — Changed documents are sent in batches of 15 to `{RAG_URL}/index` via POST. The first batch includes `reset: true` if a full rebuild is requested.
4. **Cache update** — After successful sync, the hash cache is written with all current digests.

---

## 5. End-to-End Data Flow

1. User prompt arrives at `web.py` → `/api/chat`
2. `classify_tier()` assigns CHAT/CODE/STRATEGY
3. `evaluate_capability_gate()` checks tool availability
4. `pack_history_for_ctx()` assembles context within budget
5. RAG hits retrieved from Qdrant on AGX Orin (port 6333)
6. Prompt + context + RAG chunks sent to the tier-appropriate model
7. If tools are needed, they execute from `REGISTRY`; results are appended to the thread
8. Overflow messages are compacted via `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:05 AM EST.*
