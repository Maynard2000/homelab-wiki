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
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the **capability gate** determines whether the request can be fulfilled with available tools or requires pure reasoning. It returns a structured JSON verdict:

| Intent | Meaning |
|--------|---------|
| `REASONING` | No live data needed—pure chat, math, coding help |
| `ACTION_AVAILABLE` | Needs live cluster/file/wiki data AND a matching tool exists |
| `ACTION_MISSING` | Needs an action no registered tool can perform |

### How It Works

- **`_top_candidates()`** scores every tool in `REGISTRY` against the prompt and context using stem-matching (5-char prefixes). Current-prompt stems score 3× higher than context-only stems. The top 6 candidates are passed to the LLM.
- **`evaluate_capability_gate()`** first checks for `create_tool` cues (explicit "make a tool" or confirmation of a previously offered tool scaffold). If matched, it short-circuits to `ACTION_AVAILABLE` with `mutating: True`.
- For all other prompts, it sends the candidate tool list plus the user prompt to the router model (discovered dynamically via `/models` endpoint, defaulting to `qwen2.5-3b-instruct`) with a strict JSON output schema.
- The `mutating` flag is set `True` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's token window.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 4` (minimum 1).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates **35%** of the context limit to history. It first inserts a system summary message if one exists, then packs recent messages in reverse chronological order until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages (truncated to 400 chars each) are sent to `qwen2.5-3b-instruct` to merge into a concise bullet summary under 180 words. This summary is persisted in the thread object.

The global `CTX_LIMIT` is set via environment variable (default **8192 tokens**).

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the vector database grounded in canonical Git repositories.

### Deployment & Data Flow

| Component | Host | Port |
|-----------|------|------|
| Qdrant vector DB | `agx-orin` (`192.168.1.119`) | 6333 |
| RAG API server | `agx-orin` (`192.168.1.119`) | 8002 |

- **Deployed via** Ansible playbook `deploy-orin-rag.yml` targeting `agx-orin`. Creates `/opt/raphael-rag/` with `qdrant_storage/` and `cache/` subdirectories, then runs the Qdrant container with `--restart unless-stopped`.
- **Source repos indexed**: `~/homelab-iac` and `~/lab-runner`
- **Allowed extensions**: `.md`, `.yaml`, `.yml`, `.py`
- **Skipped paths**: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`

### Incremental Sync Logic

1. Collects all eligible files from both repos.
2. Computes a SHA-256 hash (first 16 chars) of each file's content.
3. Compares against a local hash cache at `~/.cache/raphael_rag_hashes.json`.
4. Only files with changed hashes (or all files on `reset=True`) are sent to the RAG API's `/index` endpoint in batches of 15.
5. After successful sync, the hash cache is updated.

---

## 5. Wiring It All Together

The FastAPI web server (`web.py`) orchestrates the full pipeline:

1. **Incoming request** → `classify_tier()` assigns tier
2. **Tier routing** → selects target model endpoint (3B, 14B, or 32B/35B)
3. **Capability gate** → `evaluate_capability_gate()` determines if tools are needed
4. **Context packing** → `pack_history_for_ctx()` fits thread history into budget
5. **RAG retrieval** → relevant docs fetched from Qdrant for grounding
6. **Model inference** → OpenAI-compatible client calls the selected model
7. **Overflow compaction** → `compact_overflow_summary()` preserves key decisions from dropped messages

The CLI runner (`runner.py`) provides a simple interface to the same `/api/chat` endpoint on `127.0.0.1:8090`, polling task status until completion.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:55 PM EST.*
