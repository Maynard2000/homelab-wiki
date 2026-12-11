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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "deploy", "git", "wiki", "log", "restart", "service", "gpu", etc. → CODE
6. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The model replies with a single word.
7. **Hard fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the **capability gate** determines whether Raphael can actually *fulfill* the request with its registered tools. It returns a structured JSON verdict:

- **REASONING** — Purely conceptual; no live cluster data needed.
- **ACTION_AVAILABLE** — The request needs live data (files, inventory, wiki, history) *and* a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — The user asks for something no tool can perform.

It also flags `mutating: true` when the user explicitly asks to write, deploy, restart, or delete.

### How It Works

1. **Candidate tool selection** — `_top_candidates()` scores every tool in `REGISTRY` against the prompt using stem-matching (5-char prefixes). Current-prompt words score 3× (name) or 2× (description); context words score 1×. Top 8 are selected.
2. **LLM classification** — The candidate tool list is injected into `GATE_PROMPT` and sent to the router model. The model returns strict JSON with `intent`, `matched_tools`, `mutating`, and `missing_capability`.
3. **Fast-path overrides** — Hard-coded shortcuts bypass the LLM for known patterns:
   - If `rag_search` is registered and the prompt mentions "lesson", "oom", "incident", "root cause" → immediately `ACTION_AVAILABLE`.
   - If `curate_wiki` is registered and wiki-related keywords are detected → immediate match.
   - Tool creation/confirmation flows are detected via cue phrases ("make a tool", "yes", "confirm", "stage it").

---

## 3. Context Budget Manager (`history_budget.py`)

LLMs have finite context windows. The budget manager ensures conversation history fits within the allocated token limit.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 3` (a fast heuristic avoiding a tokenizer dependency).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 32% of the context limit to history. It first inserts the rolling summary (if any), then packs recent messages in reverse chronological order until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages fall out of the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` to be merged into a concise bullet summary (≤ 180 words). This preserves key technical decisions, hostnames, file paths, and outcomes.

The global `CTX_LIMIT` defaults to **8192 tokens** (configurable via the `CTX_LIMIT` environment variable in `web.py`).

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps a **Qdrant** vector database current with the latest documentation across three sources:

| Source | Location | Content |
|--------|----------|---------|
| homelab-iac | `~/homelab-iac/` | IaC configs, Ansible, YAML |
| lab-runner | `~/lab-runner/` | Python tools, scripts |
| OtterWiki | Remote via SSH (`WIKI_HOST`) | Markdown wiki pages |

### Incremental Sync Logic

1. **Document collection** — `_collect_repo_docs()` walks each local repo, filtering to `.md`, `.yaml`, `.yml`, `.py` files. It skips `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Each file's text is **redacted** (secrets stripped) before indexing.
2. **Wiki collection** — `_collect_wiki_docs()` SSHes into `WIKI_HOST`, runs a Python one-liner to collect all `.md` files from `/opt/otterwiki/app-data/repository`, and returns them as JSON.
3. **Hash-based diffing** — Each document is hashed with SHA-256 (first 16 hex chars). A local cache (`~/.cache/raphael_rag_hashes.json`) stores previous hashes. Only documents whose hash changed are re-indexed.
4. **Deletion tracking** — Files that existed in the previous hash cache but are now missing are sent as deleted document paths to Qdrant, keeping the index clean.
5. **Push to Qdrant** — Changed documents are sent to `{RAG_URL}/index` for embedding and upsert.

Recent commits added **OtterWiki** as a sync source and ensured **deleted document paths** are sent during incremental syncs.

---

## 5. Wiring & Data Flow

All four subsystems are imported and orchestrated by **`web.py`** (the FastAPI application):

```
User Prompt
    │
    ▼
classify_tier()          ← router_triage.py
    │
    ▼
evaluate_capability_gate()  ← capability_gate.py
    │
    ▼
pack_history_for_ctx()   ← history_budget.py
    │
    ▼
LLM Inference (tier-selected model via ROUTER_URL)
    │
    ▼
Tool Execution (if ACTION_AVAILABLE)
```

- **`ROUTER_URL

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:06 AM EST.*
