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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "restart", "deploy", "git", "rag", "wiki", "service", "gpu", etc. → CODE
6. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens=6` and `temperature=0.0`. The model replies with a single tier word.
7. **Hard fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the **capability gate** determines whether the request requires live tool execution and whether the required tools are actually available. It returns a structured JSON verdict:

- **REASONING** — Purely conceptual; no live cluster data needed.
- **ACTION_AVAILABLE** — The request needs live data (scan, audit, file read, wiki lookup) AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — The user commands something no registered tool can perform.

### How It Works

1. **Candidate tool selection** — `_top_candidates()` scores every tool in `REGISTRY` against the prompt and prior context using stem-matching (5-char prefixes). Top 8 candidates are passed to the gate prompt.
2. **LLM classification** — The gate prompt asks the router model to output strict JSON with `intent`, `matched_tools`, `mutating` (write/edit/deploy flag), and `missing_capability`.
3. **Fast-path overrides** — Hard-coded shortcuts bypass the LLM for known patterns:
   - Lesson/incident keywords ("lesson", "oom", "root cause") → forces `rag_search` + `read_file` + `grep_repo`.
   - Wiki curation keywords → forces `curate_wiki`.
   - Tool creation flows ("make a tool", "create a tool") → detects `create_tool` availability.
   - Confirmation cues ("yes", "confirm", "go ahead") → detects mutation intent from prior assistant messages.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's token window without losing critical information.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 3` (a fast heuristic avoiding a tokenizer dependency).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 32% of the context limit to history. It packs the rolling summary first, then fills backward from the most recent messages until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` to merge into a concise bullet summary (≤ 180 words), preserving hostnames, file paths, and technical decisions.

The global `CTX_LIMIT` is set via environment variable (default **8192 tokens**) in `web.py`.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the **Qdrant** vector database in sync with the homelab's documentation sources. It runs as a registered tool callable via the agent.

### Data Sources

| Source | Location | Content |
|--------|----------|---------|
| homelab-iac | `~/homelab-iac/` | `.md`, `.yaml`, `.yml`, `.py` files |
| lab-runner | `~/lab-runner/` | Same extensions, minus `.git`, `__pycache__` |
| OtterWiki | Remote via SSH (`WIKI_HOST`) | All `.md` files in `/opt/otterwiki/app-data/repository` |

### Incremental Sync Logic

1. **Collect** — Walks each repo, filters by extension and skip-list, redacts secrets via `redact_text()`.
2. **Hash** — Computes SHA-256 (first 16 hex chars) per document. Compares against `~/.cache/raphael_rag_hashes.json`.
3. **Diff** — Only changed or new documents are queued for re-indexing. Deleted files (present in cache but not on disk) are sent as delete commands to Qdrant.
4. **Push** — Sends the delta to `{RAG_URL}/index`. A `reset=True` flag forces a full rebuild.

Recent commits added **OtterWiki** as a source and ensured deleted document paths are sent during incremental sync, preventing stale chunks from polluting search results.

---

## 5. Wiring & Data Flow

The orchestration lives in `web.py` (FastAPI app on port **8090**):

1. User prompt arrives at `/api/chat`.
2. `classify_tier()` selects the model tier.
3. `evaluate_capability_gate()` checks tool availability.
4. `pack_history_for_ctx()` assembles the context window.
5. The assembled request is forwarded to the appropriate model backend via the OpenAI-compatible client (`API_URL`).
6. If tools are needed, the agent loop executes them and feeds results back.

The `runner.py` CLI client polls `/api/tasks/{task_id}` for async tool execution, sleeping 0.4s between polls until `done=True`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| RAG | Retrieval-Augmented Generation | Grounds LLM answers in real homelab docs via Qdrant vector search |
| TLA | Three-Letter Acronym | Shorthand used throughout configs and prompts |
| LLM | Large Language

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:46 PM EST.*
