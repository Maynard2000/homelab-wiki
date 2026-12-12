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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "restart", "deploy", "git", "rag", "wiki", "log", "service", "gpu", etc. → CODE
6. **LLM fallback** — If none of the above match, the first 500 characters are sent to the 3B model via `ROUTER_URL/chat/completions` with `max_tokens=6`, `temperature=0.0`. The response is parsed for CHAT/CODE/STRATEGY.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the **capability gate** determines whether the request requires live tool access and whether matching tools exist. It returns a structured JSON verdict:

- **REASONING** — Purely conceptual; no live cluster data needed.
- **ACTION_AVAILABLE** — Request needs live data AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

### How It Works

1. **Candidate tool selection** — `_top_candidates()` scores every tool in `REGISTRY` against the prompt and prior context using stem-matching (5-char prefixes). Top 8 candidates are passed to the gate LLM.
2. **LLM classification** — A structured prompt asks the 3B model to output strict JSON with `intent`, `matched_tools`, `mutating` (bool), and `missing_capability`.
3. **Fast-path overrides** — Hard-coded keyword checks bypass the LLM for known patterns:
   - "lesson", "oom", "incident", "root cause" → forces `rag_search` + `read_file` + `grep_repo`
   - "curate_wiki" triggers → forces `curate_wiki`
   - Tool creation confirmations ("yes", "confirm", "go ahead") → routes to `create_tool`

The `mutating` flag is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit—this feeds into the harness safety invariant.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's token window without losing critical context.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 3` (a fast heuristic avoiding a tokenizer dependency).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 32% of the context limit to history. It first inserts the rolling summary as a system message, then packs recent messages (newest-first) until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages are sent to the 3B model to merge into a concise bullet summary (≤ 180 words), preserving hostnames, file paths, and technical decisions.

The global `CTX_LIMIT` defaults to **8192 tokens** (configurable via `CTX_LIMIT` env var in `web.py`).

---

## 4. Incremental RAG Pipeline (`sync_rag.py`)

The RAG pipeline keeps the **Qdrant** vector database in sync with the homelab's documentation sources.

### Sources Indexed

| Source | Location | Content |
|--------|----------|---------|
| homelab-iac | `~/homelab-iac/` | `.md`, `.yaml`, `.yml`, `.py` files |
| lab-runner | `~/lab-runner/` | `.md`, `.yaml`, `.yml`, `.py` files |
| OtterWiki | `wiki.home` (SSH) | All `.md` files in `/opt/otterwiki/app-data/repository` |

### Incremental Sync Logic

1. **Collect** — `_collect_repo_docs()` walks each local repo, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. `_collect_wiki_docs()` SSHes to `WIKI_HOST` and collects markdown files remotely.
2. **Hash & diff** — Each document is SHA-256 hashed (first 16 chars). A local cache at `~/.cache/raphael_rag_hashes.json` stores previous hashes. Only documents with changed hashes are re-indexed.
3. **Deleted file detection** — Keys present in the old hash cache but absent from the current scan are sent as deleted document paths to Qdrant for removal.
4. **Push to Qdrant** — Changed/new documents are sent to `RAG_URL/index`. The `reset=True` flag forces a full re-index.

All text passes through `redact_text()` before indexing to strip secrets.

---

## 5. Wiring & Data Flow

The components are orchestrated in `web.py` (FastAPI app on port **8090**):

1. User prompt arrives at `/api/chat`
2. `classify_tier()` selects the model tier
3. `evaluate_capability_gate()` determines tool availability
4. `pack_history_for_ctx()` assembles the context window
5. The request is forwarded to the appropriate model via `ROUTER_URL`
6. If tools are needed, the harness executes them (4-phase state machine: PLAN → VALIDATE → EXECUTE → UPDATE_STATE)
7. `sync_rag` runs on every commit to keep Qdrant current

The CLI client (`runner.py`) hits the same `/api/chat` endpoint and polls `/api/tasks/{task_id}` for async tool execution results.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| RAG

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:25 PM EST.*
