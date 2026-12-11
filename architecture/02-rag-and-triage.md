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
5. **Tool keyword triggers** — "hardware", "ram", "status", "scan", "check", "inventory", "wiki", "log", "restart", "deploy", "git", "service", "node", "gpu", etc. → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The model replies with a single tier word.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the **capability gate** determines whether the request can be fulfilled with available tools or requires pure reasoning. It returns a structured JSON verdict:

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — The request needs live data (scan, audit, inventory, wiki, memory, etc.) AND a matching tool exists in the `REGISTRY`.
- **ACTION_MISSING** — The user commands an action no registered tool can perform.

### How It Works

1. **Top-K candidate matching** (`_top_candidates`) — Scores every tool in `REGISTRY` against the prompt and conversation context using stem-based keyword overlap. Tool names score 3×, descriptions 2×. Returns the top 8 candidates.
2. **LLM classification** — The prompt and candidate tool list are sent to the router model (discovered dynamically via `/models`, falling back to `qwen2.5-3b-instruct`). The model returns strict JSON with `intent`, `matched_tools`, `mutating` flag, and `missing_capability`.
3. **Hard-coded shortcuts** — Certain phrases bypass the LLM entirely:
   - "curate the wiki" / "discover new subjects" → immediately routes to `curate_wiki`, `wiki_read`, `wiki_search` tools.
   - "create a tool" / "build a tool" → routes to `create_tool` if registered.
   - Confirmation phrases ("yes", "confirm", "go ahead") following a prior offer → triggers the offered action.

The `mutating` flag is set to `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit—this gates whether a confirmation step is required before execution.

---

## 3. Context Budget Manager (`history_budget.py`)

With an 8K context window (`CTX_LIMIT = 8192`), Raphael must carefully pack conversation history without exceeding token limits.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 3` (a fast heuristic avoiding a tokenizer call).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 32% of the context limit to history. It first inserts a rolling summary (if one exists), then packs recent messages in reverse chronological order until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages fall out of the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` with a prompt to merge key technical decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words. This summary replaces the old messages, preserving continuity without token bloat.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG (Retrieval-Augmented Generation) pipeline keeps the vector store grounded in canonical Git files.

### Data Flow

1. **Document collection** — Scans two repos: `homelab-iac` and `lab-runner`. Only `.md`, `.yaml`, `.yml`, and `.py` files are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, and `qdrant_storage` are skipped.
2. **Change detection** — Each file's content is SHA-256 hashed (first 16 hex chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or all files on `reset=True`) are queued for re-indexing.
3. **Batch upsert** — Changed documents are sent in batches of 15 to the Qdrant index endpoint (`{RAG_URL}/index`) via POST. The first batch includes `reset: true` if a full rebuild was requested.
4. **Result** — Returns a summary like: *"RAG sync complete on hostname (IP): updated 3 changed doc(s) (12 chunks; 47 unchanged)."*

---

## 5. Wiring & Data Flow Summary

The full request lifecycle in `web.py`:

1. User prompt arrives at `/api/chat` → `classify_tier()` assigns tier.
2. `evaluate_capability_gate()` checks tool availability and mutating intent.
3. `pack_history_for_ctx()` assembles the conversation window within budget.
4. System prompt is built via `build_system_prompt()` from `tools/REGISTRY`.
5. The assembled payload is sent to the tier-appropriate model via the OpenAI-compatible client.
6. If tools are needed, they execute and results are appended before the final reply.

| Component | File | Key Dependency |
|-----------|------|----------------|
| Tier triage | `router_triage.py` | `ROUTER_URL` (config) |
| Capability gate | `capability_gate.py` | `tools/REGISTRY` |
| Context budget | `history_budget.py` | `CTX_LIMIT` env var |
| RAG sync | `sync_rag.py` | `RAG_URL`, Qdrant |

---

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:34 PM EST.*
