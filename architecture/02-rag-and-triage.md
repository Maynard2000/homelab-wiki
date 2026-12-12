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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "restart", "deploy", "git", "service", "gpu", etc. → CODE
6. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens=6` and `temperature=0.0`. The model replies with a single word.
7. **Hard default** — If the LLM call fails, falls back to STRATEGY if strategy triggers match, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage selects a tier, the **capability gate** determines whether the matched tier's tool set can actually fulfill the request. It returns a structured JSON verdict:

- **REASONING** — Purely conceptual; no live cluster data needed.
- **ACTION_AVAILABLE** — The user wants to inspect/act on live state AND a registered tool can handle it.
- **ACTION_MISSING** — The user commands an action no registered tool can perform.

### How It Works

1. **Candidate tool selection** — `_top_candidates()` scores every tool in `REGISTRY` against the prompt using stem-matching (5-char prefixes). Current-prompt stems score 3× (name) or 2× (description); context stems score 1×. Top 8 candidates are returned.
2. **LLM classification** — The candidate list and prompt are sent to the router model with `GATE_PROMPT`, which instructs strict JSON output including `intent`, `matched_tools`, `mutating` flag, and `missing_capability`.
3. **Fast-path overrides** — Hard-coded shortcuts bypass the LLM for known patterns:
   - If `rag_search` is registered and the prompt mentions "lesson", "oom", "incident", "root cause" → immediately ACTION_AVAILABLE with `rag_search`, `read_file`, `grep_repo`.
   - If `curate_wiki` is registered and wiki-related keywords match → ACTION_AVAILABLE.
   - Tool creation/confirmation flows are detected via cue phrases ("make a tool", "confirm", "stage it").

The `mutating` flag is critical: it tells the harness whether the request involves write operations (deploy, restart, commit, delete), triggering the 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) and the TOOL SAFETY INVARIANT that gates mutating tools behind explicit user confirmation.

---

## 3. Context Budget Manager (`history_budget.py`)

Every LLM call has a finite context window (`CTX_LIMIT`, default **8192 tokens**). The budget manager ensures conversation history fits without silent truncation.

### Packing Logic

`pack_history_for_ctx()` allocates **32%** of the context limit to history:

1. **Rolling summary** — If the thread has a `rolling_summary`, it's injected as a system message.
2. **Recent messages** — Walks backward from the newest message, packing user/assistant turns until the budget is exhausted.
3. **Overflow compaction** — `compact_overflow_summary()` takes messages that fell outside the window, sends them (last 8, truncated to 400 chars each) to `qwen2.5-3b-instruct`, and merges key decisions, hostnames, file paths, and outcomes into a ≤ 180-word bullet summary. This summary replaces the dropped messages in the thread.

Token estimation uses a simple heuristic: `len(text) // 3`.

---

## 4. Incremental RAG Pipeline (`sync_rag.py`)

The RAG (Retrieval-Augmented Generation) pipeline keeps a **Qdrant** vector database synchronized with the homelab's documentation.

### Sources Indexed

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac/` | Local filesystem scan |
| lab-runner | `~/lab-runner/` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

### Incremental Sync Flow

1. **Collect** — Walks all `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
2. **Hash** — Computes SHA-256 (first 16 hex chars) of each file's text content. Compares against `~/.cache/raphael_rag_hashes.json`.
3. **Diff** — Only files with changed hashes are queued for re-indexing. Deleted files (present in cache but missing on disk) are sent as deletion paths to Qdrant.
4. **Redaction** — All text passes through `redact_text()` to strip secrets before indexing.
5. **Push** — Sends changed documents to `{RAG_URL}/index`.

The wiki source is collected via SSH: a Python one-liner runs on the remote OtterWiki host, reads all `.md` files from `/opt/otterwiki/app-data/repository`, and returns JSON over stdout.

---

## 5. Wiring & Data Flow

All four subsystems are imported and orchestrated by `web.py` (the FastAPI application):

```
User Prompt
  → classify_tier()          # router_triage.py
  → evaluate_capability_gate()  # capability_gate.py
  → pack_history_for_ctx()   # history_budget.py
  → [LLM call or tool execution]
  → sync_rag (on commit)     # tools/sync_rag.py
```

- **`web.py`** imports all three modules at startup and calls them in sequence per request.
- **`runner.py`** is a CLI client that POSTs to `web.py`'s `/api/chat` endpoint on `12

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:34 PM EST.*
