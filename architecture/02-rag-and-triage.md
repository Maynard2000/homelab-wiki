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
6. **LLM fallback** — Sends the first 500 characters to the 3B model via `ROUTER_URL/chat/completions` with `max_tokens=6`, `temperature=0.0`. Parses the single-word response.
7. **Default** — Falls back to STRATEGY if strategy triggers match, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the **capability gate** determines whether the request requires live tool execution and whether those tools actually exist in the registry.

### Three Intent Classes

| Intent | Meaning |
|--------|---------|
| REASONING | Purely conceptual—no live cluster data needed |
| ACTION_AVAILABLE | Needs live data AND a matching tool exists |
| ACTION_MISSING | Needs an action no registered tool can perform |

### How It Works

1. **Fast-path RAG shortcut** — If the prompt contains keywords like "lesson", "oom", "incident", "root cause", and `rag_search` is in the registry, it immediately returns `ACTION_AVAILABLE` with `["rag_search", "read_file", "grep_repo"]`—bypassing the LLM call entirely.
2. **Tool candidate scoring** (`_top_candidates`) — Tokenizes the prompt and context, strips stop words, stems words to 5 characters, then scores each tool in `REGISTRY` by matching stems against tool names (weight 3) and descriptions (weight 2). Returns the top 8 candidates.
3. **LLM classification** — Sends a structured `GATE_PROMPT` to the router model asking it to classify the prompt against the candidate tool list. Returns strict JSON with `intent`, `matched_tools`, `mutating` (bool), and `missing_capability`.
4. **Mutation detection** — Checks for explicit write/deploy/delete cues ("make a tool", "create a tool", "restart", "deploy") and confirmation cues from the previous assistant message ("please confirm", "go ahead").

The gate output feeds into the **4-phase state machine** (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) in the harness, which decides whether to execute tools, ask for confirmation, or respond directly.

---

## 3. Context Budget Manager (`history_budget.py`)

Every LLM call has a finite **context window** (default `CTX_LIMIT=8192` tokens). The budget manager ensures conversation history fits without exceeding it.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 3` (a fast heuristic, no tokenizer needed).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 32% of the context limit to history. First inserts the rolling summary as a system message, then packs recent messages in reverse chronological order until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages fall out of the active window, the last 8 overflow messages are sent to the 3B model to merge into a concise bullet summary (≤ 180 words), preserving key decisions, hostnames, and file paths.

This prevents OOM (Out of Memory) errors on the inference nodes and keeps responses grounded in recent context.

---

## 4. Incremental RAG Pipeline (`sync_rag.py`)

The RAG (Retrieval-Augmented Generation) pipeline keeps the vector database current with the latest documentation.

### Sources Indexed

| Source | Location | Method |
|--------|----------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

### Incremental Sync Logic

1. **File collection** — Walks each repo for `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
2. **Redaction** — Every document passes through `redact_text()` to strip secrets before indexing.
3. **Hash-based diffing** — Computes SHA-256 (truncated to 16 chars) of each document's text. Compares against `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed.
4. **Deletion tracking** — Files present in the previous hash cache but absent from the current scan are sent as deleted paths to the index endpoint.
5. **Push to Qdrant** — Sends the delta to `RAG_URL/index`. The Qdrant vector database stores embeddings for semantic search.

### Recent Enhancements (from commits)

- **OtterWiki inclusion** — Wiki pages are now synced alongside repos on every commit.
- **Deleted document paths** — Incremental sync now sends removed file paths so stale vectors are purged.
- **Lesson fast-path** — Queries matching lessons, OOM incidents, or root-cause keywords are routed directly to `rag_search` without full tool-loop overhead.
- **Inline lesson prepend** — When verified lessons match, their `docs/LESSONS.md` entries are prepended in `rag_search` results for immediate grounding.

---

## 5. Wiring & Data Flow

```
User Prompt
    │
    ▼
web.py (FastAPI, port 8090)
    │
    ├─► classify_tier() ──► CHAT / CODE / STRATEGY
    │
    ├─► evaluate_capability_gate() ──► REASONING / ACTION_AVAILABLE / ACTION_MISSING
    │
    ├─► pack_history_for_ctx() ──►

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:43 PM EST.*
