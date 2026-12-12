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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "restart", "deploy", "git", "wiki", "rag", "gpu", etc. → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens=6` and `temperature=0.0`. The model replies with a single word: CHAT, CODE, or STRATEGY.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the **capability gate** determines whether the request requires live tools and whether those tools are available. It outputs a structured JSON verdict:

- **REASONING** — Purely conceptual; no live cluster data, file scan, or tool needed.
- **ACTION_AVAILABLE** — The request needs live data (inventory, files, wiki, memory) AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — The user commands an action no registered tool can perform.

It also flags **mutating** intent (write, deploy, restart, delete, commit) for safety gating.

### How It Works

1. **Candidate tool selection** — `_top_candidates()` scores every tool in `REGISTRY` against the prompt and prior context using stem-matching (5-char prefixes). The top 8 candidates are passed to the LLM.
2. **LLM classification** — A structured prompt asks the router model to return strict JSON with `intent`, `matched_tools`, `mutating`, and `missing_capability`.
3. **Fast-path overrides** — Before calling the LLM, hardcoded heuristics short-circuit common cases:
   - If `rag_search` is registered and the prompt mentions "lesson", "oom", "incident", "root cause" → immediately ACTION_AVAILABLE with `rag_search`, `read_file`, `grep_repo`.
   - If `curate_wiki` is registered and wiki-related keywords match → ACTION_AVAILABLE.
   - Tool creation confirmation cues ("yes", "confirm", "go ahead") after a prior offer → ACTION_AVAILABLE with `create_tool`.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's token window (default `CTX_LIMIT=8192`).

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 3` (a fast heuristic avoiding a full tokenizer).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 32% of the context limit to history. It first inserts a rolling summary (if one exists), then packs recent messages in reverse chronological order until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages fall outside the active window, the last 8 overflow messages are summarized by `qwen2.5-3b-instruct` into a concise bullet summary (≤ 180 words), preserving hostnames, file paths, and technical decisions. This summary is prepended to future context windows.

---

## 4. Incremental RAG Pipeline (`sync_rag.py`)

The RAG pipeline keeps the **Qdrant** vector database in sync with the homelab's knowledge sources.

### Sources Indexed

| Source | Location | Content |
|--------|----------|---------|
| homelab-iac | `~/homelab-iac/` | `.md`, `.yaml`, `.yml`, `.py` files |
| lab-runner | `~/lab-runner/` | `.md`, `.yaml`, `.yml`, `.py` files |
| OtterWiki | `WIKI_HOST` (SSH) | All `.md` files in `/opt/otterwiki/app-data/repository` |

### Incremental Sync Logic

1. **Hash-based change detection** — Each document's SHA-256 hash (first 16 chars) is stored in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed since the last run are re-indexed.
2. **Deletion tracking** — Files present in the previous hash cache but absent from the current scan are sent as deleted paths to Qdrant, keeping the index clean.
3. **Secret redaction** — All document text passes through `redact_text()` before indexing, stripping credentials and sensitive tokens.
4. **Skip rules** — Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. `inventory.json` and `static/sw.js` are also skipped.
5. **Wiki collection** — OtterWiki docs are fetched via SSH (`run_ssh`) from the wiki host, collected as JSON, then redacted locally.

---

## 5. Wiring & Data Flow

The full request lifecycle in `web.py`:

1. User prompt arrives at `/api/chat` (FastAPI, port 8090).
2. `classify_tier()` selects the model tier.
3. `evaluate_capability_gate()` determines tool availability and mutating intent.
4. `pack_history_for_ctx()` assembles the context window within budget.
5. If tools are needed, the harness executes them (4-phase state machine: PLAN → VALIDATE → EXECUTE → UPDATE_STATE).
6. `compact_overflow_summary()` runs asynchronously to keep the rolling summary fresh.
7. Response is returned with token usage and throughput metrics.

The `runner.py` CLI client hits the same `/api/chat` endpoint, polling `/api/tasks/{task_id}` for async tool executions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:09 AM EST.*
