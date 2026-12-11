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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "restart", "deploy", "git", "wiki", "rag", "log", "service", "gpu", etc. → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to the 3B model via `ROUTER_URL/chat/completions` with `max_tokens=6` and `temperature=0.0`. The model replies with a single word.
7. **Default** — If the LLM call fails, falls back to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the **capability gate** determines whether the request can actually be fulfilled with available tools. It returns a structured JSON verdict:

- **REASONING** — Purely conceptual; no live cluster data, repo scan, or tool needed.
- **ACTION_AVAILABLE** — The request needs live data *and* a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — The user asks for something no registered tool can perform.

It also flags `mutating: true` when the user explicitly requests write, deploy, restart, delete, or commit operations.

### How It Works

1. **Candidate tool selection** (`_top_candidates`) — Scores all tools in `REGISTRY` against the prompt using stem-matching (5-char prefixes). Current-prompt stems score higher than context-only stems. Top 8 candidates are selected.
2. **LLM classification** — The candidate tool list and prompt are sent to the router model with a strict JSON output schema. The model returns `intent`, `matched_tools`, `mutating`, and `missing_capability`.
3. **Fast-path overrides** — Hard-coded shortcuts bypass the LLM for known patterns (e.g., "lesson", "OOM", "root cause" → `rag_search`; wiki-related keywords → `curate_wiki`).

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's token window (`CTX_LIMIT`, default 8192 tokens).

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 3` (a fast heuristic avoiding a tokenizer dependency).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 32% of the context limit to history. It packs the rolling summary first, then fills backward from the most recent messages until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages are summarized by the 3B model into a concise bullet summary (≤ 180 words), merged with the existing summary. This preserves key technical decisions, hostnames, file paths, and outcomes.

---

## 4. Incremental RAG Pipeline (`sync_rag.py`)

The RAG pipeline keeps the vector database (Qdrant) in sync with the latest documentation across three sources:

| Source | Location | Content |
|--------|----------|---------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | Remote via SSH (`WIKI_HOST`) | `.md` files in `/opt/otterwiki/app-data/repository` |

### Incremental Sync Logic

1. **Collect** — Walks each repo, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Only allowed extensions are indexed.
2. **Hash & diff** — Each document's SHA-256 hash (first 16 chars) is compared against a local cache (`~/.cache/raphael_rag_hashes.json`). Only changed or new files are re-indexed.
3. **Deleted file detection** — Stale keys (files that existed in the previous hash cache but no longer exist on disk) are sent as deleted document paths to Qdrant, keeping the index clean.
4. **Redaction** — All text passes through `redact_text()` before indexing to strip secrets.
5. **Wiki collection** — OtterWiki docs are fetched via SSH (`run_ssh`) to the wiki host, collected as JSON, then redacted locally.

---

## 5. Wiring & Data Flow

The full request lifecycle in `web.py`:

1. User prompt arrives at `/api/chat` (FastAPI, port 8090).
2. `classify_tier()` routes to CHAT/CODE/STRATEGY.
3. `evaluate_capability_gate()` checks tool availability.
4. `pack_history_for_ctx()` assembles the context window.
5. The assembled prompt is sent to the appropriate model via the OpenAI-compatible client (`API_URL`).
6. If tools are needed, the harness executes them (4-phase state machine: PLAN → VALIDATE → EXECUTE → UPDATE_STATE).
7. Overflow messages are compacted via `compact_overflow_summary()`.

The CLI runner (`runner.py`) hits the same `/api/chat` endpoint on `127.0.0.1:8090`, polling `/api/tasks/{task_id}` for async tool execution results.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| RAG | Retrieval-Augmented Generation | Grounds model responses in real homelab docs via Qdrant vector search |
| IaC | Infrastructure as Code | The `homelab-iac` repo is one of three RAG sources |
| API | Application Programming Interface |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:37 AM EST.*
