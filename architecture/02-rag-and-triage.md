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
5. **Tool keyword triggers** — "hardware", "ram", "status", "scan", "check", "wiki", "log", "restart", "deploy", "git", "service", "node", "gpu", etc. → CODE
6. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6`, `temperature: 0.0`. Parses the single-word response.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier routing, the **capability gate** determines whether the request can be fulfilled with available tools or requires pure reasoning. It returns a structured JSON verdict.

### Gate Verdicts

| Intent | Meaning |
|--------|---------|
| `REASONING` | No live cluster data needed; pure conceptual/math help |
| `ACTION_AVAILABLE` | Tool exists in `REGISTRY` to fulfill the request |
| `ACTION_MISSING` | No tool can perform the requested action |

### How It Works

1. **Tool candidate selection** — `_top_candidates()` scores all tools in `REGISTRY` against the prompt using stem-matching (5-char prefixes). Current-prompt words score ×3, context words score ×2. Top 8 candidates are passed to the LLM.
2. **LLM classification** — A structured prompt asks the router model to return strict JSON with `intent`, `matched_tools`, `mutating` (boolean), and `missing_capability`.
3. **Mutation detection** — The gate flags `mutating: true` when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit. Mutating tools include: `remember_fact`, `git_sync`, `wiki_write`, `wiki_manage`, `restart_service`, `update_topology_cfg`, `create_tool`, `save_screenshot`.
4. **Create-tool confirmation gate** — If the previous assistant message offered tool creation ("via create_tool if you confirm"), the gate recognizes confirmation cues ("yes", "confirm", "go ahead", "do it", "proceed", "stage it") and routes to `create_tool` with `mutating: true`.

The gate calls `_get_router_model()` which queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct`.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's token window.

### Key Mechanics

- **`CTX_LIMIT`** — Configured via environment variable (default **8192** tokens).
- **Budget allocation** — History is capped at **35%** of `CTX_LIMIT` (≈ 2,867 tokens by default).
- **`est_tokens()`** — Estimates tokens as `len(text) // 4` (fast heuristic, no tokenizer dependency).
- **`pack_history_for_ctx()`** — Walks messages in reverse (most recent first), accumulating until budget is exhausted. Prepends a system message with the thread's rolling summary if one exists.
- **`compact_overflow_summary()`** — When messages drop out of the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` with a prompt to merge key technical decisions, hostnames, file paths, and outcomes into a ≤ 180-word bullet summary. This summary is stored on the thread object and reused in future context packing.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the Qdrant vector store synchronized with canonical Git repositories.

### Data Flow

1. **Source collection** — Scans `~/homelab-iac` and `~/lab-runner` for files with extensions `.md`, `.yaml`, `.yml`, `.py`. Skips `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
2. **Change detection** — SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or all files on `reset=True`) are queued for re-indexing.
3. **Batch upsert** — Changed docs are sent in batches of 15 to `RAG_URL/index` via POST. The response reports `upserted` chunk count.
4. **Node resolution** — `_rag_node_label()` resolves the RAG host's IP against `inventory.json` to produce a human-readable `hostname (IP)` label in the sync result message.

---

## 5. Wiring in `web.py`

All four subsystems are imported and orchestrated in the FastAPI application:

```
from router_triage import classify_tier
from capability_gate import evaluate_capability_gate
from history_budget import pack_history_for_ctx, compact_overflow_summary
```

The `ChatReq` model accepts `prompt`, `thread_id`, `target_node` (default `"auto"`), and `mode` (default `"agent"`). The chat endpoint:

1. Calls `classify_tier()` to select the model tier.
2. Calls `evaluate_capability_gate()` to check tool availability and mutation flags.
3. Calls `pack_history_for_ctx()` to build the context window within budget.
4. Invokes the LLM via the OpenAI-compatible client pointed at `API_URL`.
5. If tools are matched, executes them and loops back for multi-step reasoning.

The `sync_rag` tool is registered in `REGISTRY` and can be invoked by the agent or triggered externally to keep the knowledge base fresh.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:08 AM EST.*
