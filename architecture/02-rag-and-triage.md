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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "discover", "service", "node", "gpu", "display", "result", "detail", "show", "output", "list" → CODE
6. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6`, `temperature: 0.0`. Parses the response for the first matching tier word.
7. **Hard fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the capability gate determines whether the request needs live tools and whether those tools are available.

### Three Intent Classifications

| Intent | Meaning |
|--------|---------|
| REASONING | No live data needed — pure knowledge/math/chat |
| ACTION_AVAILABLE | Needs live state AND a matching tool exists |
| ACTION_MISSING | Needs an action but no tool can perform it |

### How It Works

1. **`create_tool` fast-path** — If the user says "make a tool", "create a tool", "build a tool", etc., or confirms a prior offer ("yes", "go ahead", "proceed") when `create_tool` is in the registry, the gate immediately returns `ACTION_AVAILABLE` with `mutating: True`.
2. **Coding cue bypass** — Prompts matching embedded-systems or educational cues ("arduino", "esp32", "stm32", "pwm", "uart", "spi", "i2c", "register", "bare metal", "how would i", "explain", "what is") are classified as `REASONING` to avoid unnecessary tool lookups.
3. **Candidate tool scoring** — The `_top_candidates()` function scores every tool in `REGISTRY` against the prompt and prior assistant context using stem-matching (first 5 chars of words ≥ 6 chars). Current-prompt matches score 2–3× higher than context-only matches. The top 6 candidates are passed to the LLM.
4. **LLM classification** — A structured JSON prompt is sent to the router model (discovered via `/models` endpoint, defaulting to `qwen2.5-3b-instruct`). The LLM returns `{"intent", "matched_tools", "mutating", "missing_capability"}`.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's token window.

### Key Mechanics

- **Token estimation** — `est_tokens()` uses a simple heuristic: `len(text) // 4` (minimum 1).
- **Budget allocation** — `pack_history_for_ctx()` allocates **35%** of the active context limit (`CTX_LIMIT`, default 8192 tokens) to conversation history.
- **Packing order** — A prior conversation summary (if any) is inserted first as a system message, then recent messages are added in reverse chronological order until the budget is exhausted.
- **Overflow compaction** — `compact_overflow_summary()` takes messages that fell outside the active window, truncates each to 400 chars, and asks `qwen2.5-3b-instruct` to merge key decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the Qdrant vector database synchronized with canonical Git repositories.

### Data Flow

1. **Document collection** — `_collect_repo_docs()` walks `~/homelab-iac` and `~/lab-runner`, collecting `.md`, `.yaml`, `.yml`, and `.py` files while skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
2. **Change detection** — Each file's SHA-256 hash (first 16 chars) is compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are queued for indexing.
3. **Batch upsert** — Changed documents are sent in batches of 15 to the Qdrant RAG server's `/index` endpoint (port 6333 on `agx-orin` at `192.168.1.118` via the `deploy-orin-rag.yml` Ansible playbook).
4. **Hash cache update** — After successful sync, the hash cache is rewritten with current digests.

### Deployment

The RAG stack runs on `agx-orin` (`192.168.1.118`) under `/opt/raphael-rag/` with Qdrant exposed on port 6333 and the RAG API on port 8002, deployed via the `deploy-orin-rag.yml` Ansible playbook.

---

## 5. Wiring It All Together (`web.py`)

The FastAPI application in `web.py` orchestrates the full pipeline:

- **`CTX_LIMIT`** is read from the environment (default 8192).
- **Thread storage** uses `chat_threads.json` with a `.bak` fallback and a `threading.RLock` for concurrency safety.
- **Request flow**: incoming prompt → `classify_tier()` → `evaluate_capability_gate()` → `pack_history_for_ctx()` → model inference → tool execution (if approved) → response.
- **CLI access** via `runner.py` posts to `http://12

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:11 AM EST.*
