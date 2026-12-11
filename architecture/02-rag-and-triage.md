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
4. **Short-prompt heuristic** — ≤ 4 words with no known target identifiers (hostnames like `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, or file extensions `.py`, `.yml`, `.md`, `.json`) → CHAT
5. **Tool keyword triggers** — "hardware", "ram", "status", "scan", "check", "wiki", "log", "restart", "deploy", "git", "service", "node", "gpu", etc. → CODE
6. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The model replies with a single word.
7. **Default** — If the LLM call fails, falls back to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the **capability gate** determines whether the matched model tier actually has the tools needed to fulfill the request. It classifies intent into one of three outcomes:

- **REASONING** — Purely conceptual; no live cluster data, file access, or tool invocation needed.
- **ACTION_AVAILABLE** — The request requires live data or an action, and a matching tool exists in the `REGISTRY`.
- **ACTION_MISSING** — The request demands an action no registered tool can perform.

### How It Works

1. **Candidate tool selection** — `_top_candidates()` scores every tool in `REGISTRY` against the prompt using stem-matching (5-char prefixes). Current-prompt words score 3× in tool names, 2× in descriptions; context words score 1×. The top 8 candidates are returned.
2. **LLM classification** — The prompt and candidate tool list are sent to the router model with a strict JSON output schema (`intent`, `matched_tools`, `mutating`, `missing_capability`).
3. **Shortcut rules** — Hard-coded pattern matching bypasses the LLM for known flows:
   - "curate the wiki" / "discover wiki" → immediately routes to `curate_wiki` tool.
   - "make a tool" / "create a tool" → routes to `create_tool` if present in registry.
   - Confirmation cues ("yes", "confirm", "go ahead") following a prior offer → auto-approves the pending action.

The `mutating` flag is set to `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit—this gates destructive operations behind approval.

---

## 3. Context Budget Manager (`history_budget.py`)

Every model has a finite context window. The budget manager ensures conversation history never exceeds the allocated token budget.

### Key Mechanics

- **Token estimation** — `est_tokens()` uses a simple heuristic: `len(text) // 3` (approximately 3 characters per token for English/mixed content).
- **Budget allocation** — `pack_history_for_ctx()` allocates **32%** of the active context limit to conversation history. The remaining 68% is reserved for the system prompt, RAG context, and the model's response.
- **Packing strategy** — Messages are packed from most-recent backward. A rolling summary (if present) is inserted first as a system message. Once the budget is exhausted, older messages are dropped.
- **Overflow compaction** — `compact_overflow_summary()` takes the messages that fell out of the window (last 8, truncated to 400 chars each) and asks `qwen2.5-3b-instruct` to merge them into a concise bullet summary under 180 words. This summary is stored in the thread and reused in future turns.

The `CTX_LIMIT` environment variable (default `8192`) controls the total context window. On the 64K `agx-orin` node, this is raised significantly, allowing much larger context budgets.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG (Retrieval-Augmented Generation) pipeline keeps a **Qdrant** vector database synchronized with the canonical Git repositories.

### Data Flow

1. **Document collection** — `_collect_repo_docs()` walks two repos: `~/homelab-iac` and `~/lab-runner`. It indexes only `.md`, `.yaml`, `.yml`, and `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
2. **Change detection** — Each file's content is hashed with SHA-256 (first 16 hex chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`. Only files whose hash changed (or all files on `reset=True`) are re-indexed.
3. **Batch upsert** — Changed documents are sent in batches of 15 to the Qdrant `/index` endpoint (`RAG_URL`). The response reports the number of chunks upserted.
4. **Result reporting** — Returns a summary like: *"RAG sync complete on `agx-orin` (10.x.x.x): updated 3 changed doc(s); 47 unchanged."*

---

## 5. Wiring & Data Flow

All four subsystems are orchestrated by `web.py` (FastAPI application):

- **`/api/chat`** endpoint receives a `ChatReq` (prompt, thread_id, target_node, mode).
- Calls `classify_tier()` → determines model tier.
- Calls `evaluate_capability_gate()` → determines tool availability.
- Calls `pack_history_for_ctx()` → assembles the context window.
- Builds the system prompt via `build_system_prompt()` from the tool registry.
- Sends the final payload to the appropriate model via the OpenAI-compatible client pointed at `API_URL`.

The `runner.py` CLI script provides a headless interface, polling `/api/chat` and `/api/tasks/{task_id}` for async tool execution results.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:52 PM EST.*
