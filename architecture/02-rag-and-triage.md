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
5. **Tool keyword triggers** — "hardware", "ram", "status", "scan", "check", "restart", "deploy", "git", "wiki", "rag", "service", "node", "gpu", etc. → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.
7. **Default** — Falls back to STRATEGY if strategy triggers exist, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the **capability gate** determines whether the user's request can actually be fulfilled with the tools currently available. It classifies intent into one of three outcomes:

- **REASONING** — Purely conceptual; no live cluster data, file scan, or tool needed.
- **ACTION_AVAILABLE** — The request needs live data AND a matching tool exists in the registry.
- **ACTION_MISSING** — The request requires an action no registered tool can perform.

### How It Works

1. **Fast-path keyword checks** — Hard-coded cues for tool creation (`"create a tool"`, `"build a tool"`) and wiki curation (`"curate the wiki"`) are matched first, bypassing the LLM call entirely.
2. **Candidate tool selection** (`_top_candidates`) — A lightweight TF-style scorer matches prompt words (and prior context words) against tool names and descriptions in `REGISTRY`. The top *k=8* tools are selected as candidates.
3. **LLM classification** — The prompt plus candidate tool list is sent to the router model (fetched dynamically from `/models`, defaulting to `qwen2.5-3b-instruct`). The model returns strict JSON with `intent`, `matched_tools`, `mutating` (boolean), and `missing_capability`.
4. **Mutation flag** — `mutating: true` is set only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit. This flag gates whether a confirmation step is required before execution.

### Tier-Aware Tool Scoping

Recent commits (`b841af6`, `885434c`, `e83714b`) introduced **lean scoped tools** to reduce prefill latency and RAM pressure on memory-constrained nodes:

- **64K context nodes** (e.g., `agx-orin` at 32768 tokens) receive the **static full tool prefix**.
- **8K context nodes** receive **lean core_ro scoping**—a reduced tool set that fits within the smaller context window.
- The `find_tool` meta-tool is included in the capability gate's base scoping so the model can discover tools even in lean mode.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's active context window without exceeding token limits.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 3` (a fast heuristic avoiding a full tokenizer).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates **32% of the active context limit** to history. It packs a rolling summary (if present) first, then fills backward from the most recent messages until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages are summarized by `qwen2.5-3b-instruct` into a concise bullet summary under 180 words. This preserves key technical decisions, hostnames, file paths, and outcomes.

The `CTX_LIMIT` environment variable (default `8192`) sets the base context window. The `agx-orin` node has been synced to `active_ctx_limit: 32768` (commit `b28c9f1`), giving it 4× the history budget.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the vector store grounded in canonical Git sources.

### Data Flow

1. **Source collection** — Scans `~/homelab-iac` and `~/lab-runner` for `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
2. **Change detection** — Each file's SHA-256 hash (first 16 chars) is compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed.
3. **Batch upsert** — Changed documents are sent in batches of 15 to the Qdrant RAG index endpoint (`{RAG_URL}/index`) via POST. The first batch includes `reset: true` when a full rebuild is requested.
4. **Cache update** — After successful sync, the hash cache is written back to disk.

---

## 5. Wiring in `web.py`

All four subsystems are imported and orchestrated in the FastAPI application (`web.py`):

```
from router_triage import classify_tier
from capability_gate import evaluate_capability_gate
from history_budget import pack_history_for_ctx, compact_overflow_summary
```

The request flow is: **incoming prompt → `classify_tier()` → `evaluate_capability_gate()` → `pack_history_for_ctx()` → model inference → response**. The `sync_rag` tool is registered in the tool registry and invoked on demand or via scheduled curation.

---

## Learning Corner: Acronyms (TLAs) & Key

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:03 PM EST.*
