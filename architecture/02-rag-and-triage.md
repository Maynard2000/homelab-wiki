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
4. **Short-prompt heuristic** — ≤ 4 words with no known target identifiers (hostnames like `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, or file extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`) → CHAT
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "service", "node", "gpu", "display", "result", "detail", "show", "output", "list" → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns no recognizable tier, the function defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the **capability gate** determines whether the request can be fulfilled with available tools, requires pure reasoning, or demands a capability that doesn't exist.

### Intent Classification

The gate classifies every prompt into one of three intents:

| Intent | Meaning |
|--------|---------|
| REASONING | Conceptual question needing no live data |
| ACTION_AVAILABLE | Request matches a registered tool |
| ACTION_MISSING | Request needs a tool that doesn't exist |

### How It Works

1. **Tool candidate scoring** — `_top_candidates()` performs stem-based keyword matching against the tool `REGISTRY`. Each tool's name and description are scored against the prompt's words (weight 3 for name matches, 2 for description matches) and context words (weight 1). The top 8 candidates are returned.

2. **LLM classification** — The top candidates are injected into `GATE_PROMPT` and sent to the router model (fetched dynamically from `/models`, defaulting to `qwen2.5-3b-instruct`). The LLM returns strict JSON with `intent`, `matched_tools`, `mutating` flag, and `missing_capability`.

3. **Hardcoded overrides** — Before the LLM call, the gate checks for `create_tool` cues ("make a tool", "build a tool", etc.) and confirmation cues ("yes", "confirm", "go ahead") when the previous assistant message offered tool creation. These bypass the LLM entirely.

4. **Mutating flag** — Set to `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit. Recent commits added `reset_sandbox` to the mutating tools confirmation gate, requiring explicit user approval before execution.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's token window.

### Key Mechanics

- **Token estimation** — `est_tokens()` uses a simple heuristic: `len(text) // 4` (minimum 1 token).
- **Budget allocation** — `pack_history_for_ctx()` allocates **35%** of the active context limit (`CTX_LIMIT`, default 8192) to conversation history. The remaining 65% is reserved for system prompts, RAG context, and the current response.
- **Packing strategy** — Messages are packed from most recent to oldest. A thread summary (if present) is included first as a system message. Messages are added until the budget is exhausted.
- **Overflow compaction** — `compact_overflow_summary()` takes messages that fell outside the active window and asks `qwen2.5-3b-instruct` to merge them into a concise bullet summary (under 180 words), preserving key technical decisions, hostnames, file paths, and outcomes. This summary replaces the dropped messages in future turns.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the vector store grounded in canonical Git files.

### Data Flow

1. **Source collection** — `_collect_repo_docs()` scans two repositories: `~/homelab-iac` and `~/lab-runner`. It includes only `.md`, `.yaml`, `.yml`, and `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` directories.

2. **Change detection** — Each file's content is hashed (SHA-256, first 16 chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`. Only files whose hash changed (or all files on `reset=True`) are re-indexed.

3. **Batch upsert** — Changed documents are sent in batches of 15 to the Qdrant RAG index endpoint (`{RAG_URL}/index`) via POST. The response reports the number of chunks upserted.

4. **Node identification** — `_rag_node_label()` resolves the RAG host's IP against `~/lab-runner/inventory.json` to produce a human-readable hostname label in the sync result message.

---

## 5. Wiring & Integration (`web.py`)

All four subsystems are imported and orchestrated in `web.py`, the FastAPI application serving the Raphael web interface:

- `classify_tier` is called on every incoming `/api/chat` request to select the target model.
- `evaluate_capability_gate` runs after triage to determine tool availability and mutating status.
- `pack_history_for_ctx` and `compact_overflow_summary` manage thread history before sending to the model.
- `sync_rag` is registered as a tool in the `REGISTRY` and can be invoked by the agent or triggered manually.

The web server runs on `127.0.0.1:8090` by default. The CLI runner (`runner.py`) posts to this endpoint and polls for task completion. The `CTX_LIMIT` environment variable (default `8

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:16 AM EST.*
