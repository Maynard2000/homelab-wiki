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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "deploy", "git", "restart", "service", "gpu", etc. → CODE
6. **LLM fallback** — If none of the above match, the prompt is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with a strict system prompt (`TRIAGE_SYSTEM`) and `max_tokens: 6`. The model must reply with exactly one word.
7. **Final fallback** — If the LLM call fails or times out (2.5 s), defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the **capability gate** determines whether Raphael can actually *fulfil* the request with its registered tools. It returns a structured JSON verdict:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Pure conceptual/math/coding help — no live cluster data needed |
| `ACTION_AVAILABLE` | Request needs live data AND a matching tool exists |
| `ACTION_MISSING` | Request needs an action no registered tool can perform |

### How It Works

1. **Candidate tool selection** — `_top_candidates()` scores every tool in `REGISTRY` against the prompt and prior context using stem-matching (5-char prefixes). Top 8 candidates are passed to the gate LLM.
2. **LLM classification** — The gate prompt (`GATE_PROMPT`) asks the router model to output strict JSON with `intent`, `matched_tools`, `mutating` (bool), and `missing_capability`.
3. **Fast-path overrides** — Before calling the LLM, hardcoded checks short-circuit common patterns:
   - If `rag_search` is registered and the prompt mentions "lesson", "incident", "root cause", "OOM", or "status=9" → immediately `ACTION_AVAILABLE` with `["rag_search", "read_file", "grep_repo"]`.
   - If `curate_wiki` is registered and wiki-related keywords appear → similar fast path.
   - Tool creation/confirmation flows (`"create a tool"`, `"yes"`, `"confirm"`) are detected from prior assistant messages.

The `mutating` flag is critical: it tells the harness whether the request involves write operations (deploy, restart, commit, delete), triggering additional safety checks and user confirmation flows.

---

## 3. Context Budget Manager (`history_budget.py`)

LLMs have finite context windows. The budget manager ensures conversation history never exceeds the allocated token budget.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 3` (a fast heuristic avoiding a tokenizer dependency).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 32% of the context limit to history. It packs the rolling summary first, then fills backwards from the most recent messages until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` to produce a ≤ 180-word bullet summary. This summary is merged into the thread's `rolling_summary` field, preserving key decisions, hostnames, and file paths.

The global `CTX_LIMIT` (default 8192 tokens, configurable via env var) is set in `web.py` and passed down to the budget manager per request.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps a **Qdrant** vector database current with the latest documentation across three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

### Incremental Sync Logic

1. **Document collection** — `_collect_repo_docs()` walks each repo, filtering to `.md`, `.yaml`, `.yml`, `.py` files while skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Each file's text is redacted via `redact_text()` before indexing.
2. **Wiki collection** — `_collect_wiki_docs()` SSHes into the OtterWiki host and runs an inline Python script to collect all `.md` files from `/opt/otterwiki/app-data/repository`.
3. **Hash-based diffing** — A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks each document's content digest. Only changed or new documents are sent for re-indexing.
4. **Deletion tracking** — Files that existed in the previous hash cache but no longer appear on disk are sent as deleted document paths to Qdrant, keeping the index clean.
5. **Index push** — Changed documents are POSTed to `{RAG_URL}/index` for embedding and upsert into Qdrant.

Recent commits added OtterWiki as a sync source and ensured deleted document paths are sent during incremental syncs.

---

## 5. Wiring & Data Flow

All four subsystems are imported and orchestrated in `web.py` (the FastAPI application):

```
User Prompt
  → classify_tier()          # router_triage.py
  → evaluate_capability_gate()  # capability_gate.py
  → pack_history_for_ctx()   # history_budget.py
  → Model Inference (tier-selected)
  → Tool Execution (if ACTION_AVAILABLE)
  → Response
```

- **`web.py`** imports `classify_tier`, `evaluate_capability_gate`, `pack_history_for_ctx`, and `compact_overflow_summary` at module level.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:22 AM EST.*
