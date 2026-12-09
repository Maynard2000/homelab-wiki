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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "restart", "deploy", "git", "service", "node", "gpu", "rag", "wiki", "log", etc. → CODE
6. **LLM fallback** — sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6`, `temperature: 0.0`. Parses the response for the first matching tier word.
7. **Default** — falls back to STRATEGY if strategy triggers match, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the **capability gate** determines whether the request can be fulfilled with available tools or requires pure reasoning.

### Intent Classification

The gate classifies every prompt into one of three intents:

- **REASONING** — general concepts, math, coding help, chat needing no live cluster data
- **ACTION_AVAILABLE** — needs live state/files/wiki/memory AND a matching tool exists in `REGISTRY`
- **ACTION_MISSING** — needs an external action no tool can perform

### Tool Candidate Selection (`_top_candidates`)

Before the LLM gate call, `_top_candidates()` scores all registered tools against the prompt using stem-matching:

- Current-prompt word stems score **3×** if found in tool name, **2×** in description
- Context words score **1×**
- Top 6 candidates are passed to the gate prompt

### Special Cases

- **`create_tool` gate** — if the user says "make a tool", "create a tool", "build a tool", etc., or confirms a prior offer ("yes", "go ahead", "stage it"), the gate short-circuits to `ACTION_AVAILABLE` with `create_tool` matched and `mutating: True`.
- **Coding cues** — phrases like "how would I", "bare metal", "arduino", "esp32", "register", "pwm", "uart" are detected to route toward code generation.

The gate queries the router's model endpoint to discover the active model name, defaulting to `qwen2.5-3b-instruct`.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's token window.

### Key Functions

- **`est_tokens(text)`** — estimates tokens as `len(text) // 4` (minimum 1)
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — allocates **35%** of the context limit to history. It first inserts a system message with the thread's rolling summary, then packs recent messages (newest-first) until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — when messages drop out of the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` to merge into a concise bullet summary (≤ 180 words, `max_tokens: 260`).

### Wiring in `web.py`

The global `CTX_LIMIT` is read from the environment (default **8192**). Thread history is capped at `MAX_HISTORY = 16` messages. The `pack_history_for_ctx` function is called before every LLM completion to build the message array.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps a Qdrant vector database in sync with canonical Git repositories.

### Deployment

- **Qdrant** runs as a Docker container (`raphael-qdrant`) on `agx-orin` (`192.168.1.105`), port **6333**, with storage on NVMe at `/opt/raphael-rag/qdrant_storage`.
- **RAG API** listens on port **8002** on the same node.
- Deployed via Ansible playbook `deploy-orin-rag.yml`.

### Sync Logic

The `sync_rag.py` tool performs **incremental indexing**:

1. Collects `.md`, `.yaml`, `.yml`, `.py` files from `~/homelab-iac` and `~/lab-runner`
2. Skips `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
3. Computes SHA-256 hashes (first 16 chars) per file
4. Compares against `~/.cache/raphael_rag_hashes.json`
5. Only changed files are sent to the RAG index endpoint in batches of **15 documents**
6. Hash cache is updated after successful sync

---

## 5. End-to-End Data Flow

```
User Prompt
  → classify_tier() → CHAT | CODE | STRATEGY
  → evaluate_capability_gate() → REASONING | ACTION_AVAILABLE | ACTION_MISSING
  → pack_history_for_ctx() → budgeted message array
  → LLM completion (tier-selected model)
  → [if ACTION_AVAILABLE] tool execution → result appended
```

The FastAPI app (`web.py`) orchestrates all four subsystems in sequence, exposing `/api/chat` as the primary entry point. The CLI runner (`runner.py`) polls `/api/tasks/{task_id}` for async tool execution results.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:30 PM EST.*
