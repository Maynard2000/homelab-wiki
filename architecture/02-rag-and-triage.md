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
6. **LLM fallback** — If none of the above match, the prompt is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The model replies with a single word.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the **capability gate** determines whether Raphael can actually fulfill the request with available tools. It returns a structured JSON verdict:

- **REASONING** — Purely conceptual; no live cluster data, repo scan, or tool needed.
- **ACTION_AVAILABLE** — The request requires live data AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — The user commands an action no registered tool can perform.

### How It Works

1. **Candidate tool selection** — `_top_candidates()` scores every tool in `REGISTRY` against the prompt using stem-matching (5-char prefixes). Current-prompt words score 3× in tool names, 2× in descriptions; context words score 1×. Top 8 candidates are selected.
2. **LLM classification** — The prompt plus candidate tool list is sent to the router model with a strict JSON output schema. The model returns `intent`, `matched_tools`, `mutating` (bool), and `missing_capability`.
3. **Fast-path overrides** — Before calling the LLM, hardcoded checks short-circuit common cases:
   - If `rag_search` is registered and the prompt mentions "lesson", "oom", "incident", "root cause" → immediately `ACTION_AVAILABLE` with `rag_search`, `read_file`, `grep_repo`.
   - If `curate_wiki` is registered and wiki-related keywords match → immediate action.
   - Tool creation flows (`create_tool`, staging, confirmation cues) are detected from prior assistant messages.

The `mutating` flag is set to `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit—this gates the harness's approval workflow.

---

## 3. Context Budget Manager (`history_budget.py`)

LLMs have finite context windows. The budget manager ensures conversation history fits within the allocated token limit without silently dropping critical information.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 3` (a fast heuristic avoiding a tokenizer dependency).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 32% of the context limit to history. It first inserts the rolling summary as a system message, then packs recent messages in reverse chronological order until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages fall outside the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` to produce a merged bullet summary under 180 words. This summary replaces the old one, preserving key technical decisions, hostnames, file paths, and outcomes.

The context limit itself is configurable via the `CTX_LIMIT` environment variable (default: 8192 tokens).

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the vector database (Qdrant) synchronized with the homelab's documentation and code.

### Sources Indexed

| Source | Location | Content |
|--------|----------|---------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` files |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` files |
| OtterWiki | Remote via SSH (`WIKI_HOST`) | All `.md` files in `/opt/otterwiki/app-data/repository` |

### Incremental Sync Logic

1. **Document collection** — Files are walked recursively, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Sensitive files like `inventory.json` and `static/sw.js` are excluded.
2. **Secret redaction** — Every document passes through `redact_text()` before indexing to strip credentials.
3. **Hash-based diffing** — Each document's SHA-256 hash (first 16 chars) is compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new documents are re-indexed.
4. **Deletion detection** — Files present in the previous hash cache but absent from the current scan are sent as deleted document paths to Qdrant, keeping the index clean.
5. **Push to Qdrant** — Changed documents are sent to the `/index` endpoint on the RAG node (`RAG_URL`).

---

## 5. Wiring & Data Flow

The full request lifecycle in `web.py`:

1. User prompt arrives at `POST /api/chat`
2. `classify_tier()` selects the model tier
3. `evaluate_capability_gate()` checks tool availability and mutating intent
4. `pack_history_for_ctx()` assembles the context window
5. The assembled prompt is sent to the appropriate model via the OpenAI-compatible client pointed at `API_URL`
6. If tools are invoked, results are appended and the loop continues
7. Overflow messages are compacted via `compact_overflow_summary()` for future turns

The `runner.py` CLI client hits the same `/api/chat` endpoint on `127.0.0.1:8

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:55 PM EST.*
