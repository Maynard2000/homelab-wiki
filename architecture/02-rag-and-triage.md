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
5. **Tool keyword triggers** — "hardware", "ram", "status", "scan", "check", "restart", "deploy", "git", "wiki", "rag", "log", "service", "gpu", etc. → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens=6` and `temperature=0.0`. The model replies with a single word.
7. **Default** — If the LLM call fails, falls back to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the **capability gate** determines whether Raphael can actually *fulfill* the request with available tools. It returns a structured JSON verdict:

- **REASONING** — Purely conceptual; no live cluster data needed.
- **ACTION_AVAILABLE** — The request needs live data (files, inventory, wiki, history) AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — The user asks for something no registered tool can do.

It also sets a `mutating` flag (true only if the user explicitly asks to write, deploy, restart, delete, or commit) and identifies `matched_tools`.

### How It Works

1. **Fast-path keyword checks** — Certain keywords (e.g., "lesson", "oom", "incident", "root cause") immediately map to `rag_search`, `read_file`, `grep_repo` without an LLM call.
2. **Tool candidate scoring** (`_top_candidates()`) — A lightweight TF-style scorer matches prompt words (with 5-char stemming) against tool names and descriptions in `REGISTRY`. Top 8 candidates are selected.
3. **LLM classification** — The prompt plus candidate tool list is sent to the router model with a strict JSON output schema. The response is parsed for `intent`, `matched_tools`, `mutating`, and `missing_capability`.
4. **Confirmation flow** — If the previous assistant message offered a tool creation or mutation, the gate checks for confirmation cues ("yes", "confirm", "go ahead", "proceed") to authorize execution.

---

## 3. Context Budget Manager (`history_budget.py`)

LLMs have finite context windows. The budget manager ensures conversation history fits within the configured `CTX_LIMIT` (default **8192 tokens**, set via environment variable).

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 3` (a fast heuristic avoiding a tokenizer dependency).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates **32%** of the context limit to history. It first inserts a rolling summary (if one exists), then packs recent messages from newest to oldest until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages fall out of the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` to produce a concise bullet summary (≤ 180 words) that is merged into the rolling summary. This preserves key technical decisions, hostnames, file paths, and outcomes.

---

## 4. Incremental RAG Pipeline (`sync_rag.py`)

The RAG pipeline keeps the **Qdrant** vector database in sync with the homelab's documentation sources. It runs as a registered tool (`sync_rag`) and supports both full rebuilds and incremental updates.

### Data Sources

| Source | Location | Content |
|--------|----------|---------|
| homelab-iac | `~/homelab-iac/` | `.md`, `.yaml`, `.yml`, `.py` files |
| lab-runner | `~/lab-runner/` | Same extensions |
| OtterWiki | Remote via SSH (`WIKI_HOST`) | All `.md` files in repo |

### Incremental Sync Logic

1. **Collect** — Walks each repo, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Only allowed extensions are indexed.
2. **Hash comparison** — Each document's text is SHA-256 hashed (first 16 hex chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`.
3. **Delta detection** — Only documents whose hash changed (or all, on `reset=True`) are sent for re-indexing.
4. **Deletion tracking** — Files that existed in the previous hash cache but no longer appear on disk are sent as deleted document paths to Qdrant, keeping the index clean.
5. **Secret redaction** — All document text passes through `redact_text()` before indexing, stripping credentials and sensitive data.
6. **Push to Qdrant** — Documents are sent to the `/index` endpoint on the RAG node (configured via `RAG_URL`).

---

## 5. How It All Wires Together

The entry point is `web.py` (FastAPI app on port **8090**). When a chat request arrives at `/api/chat`:

1. `classify_tier()` selects the model tier.
2. `evaluate_capability_gate()` checks tool availability and mutation safety.
3. `pack_history_for_ctx()` assembles the context window within budget.
4. If RAG grounding is needed, `rag_search` queries Qdrant for relevant documents.
5. The assembled prompt is sent to the appropriate model via the router.
6. `compact_overflow_summary()` runs asynchronously to preserve dropped context.

The `runner.py` CLI client hits the same `/api/chat` endpoint, polling `/api/tasks/{task_id}` for async tool execution results.

Recent commits show active hardening: a 4-phase state machine (PLAN

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:42 PM EST.*
