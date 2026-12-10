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
4. **Short-prompt heuristic** — ≤ 4 words with no known target identifiers (hostnames like `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `pi4-worker-01`, `cluster`, or file extensions `.py`, `.yml`, `.md`, `.json`) → CHAT
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "service", "node", "gpu", "show", "list" → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first tier keyword found.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the capability gate determines whether the request requires live cluster tools and whether those tools are available. It returns a structured intent classification.

### Intent Categories

- **REASONING** — Purely conceptual questions needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — Request to scan, audit, check, verify, inspect, read, or list live state AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an external action that NO registered tool can perform.

### How It Works

1. **Tool candidate scoring** — `_top_candidates()` performs stem-based keyword matching against the tool registry (`REGISTRY`). It extracts meaningful words (≥3 chars, stop-word filtered) from the prompt and prior context, scores each tool by name/description overlap, and returns the top 8 candidates.
2. **LLM classification** — The prompt plus candidate tool list is sent to the router model with a strict JSON output schema. The model returns `intent`, `matched_tools`, `mutating` (boolean), and `missing_capability`.
3. **Short-circuit rules** — Before calling the LLM, the gate checks for explicit `create_tool` cues ("make a tool", "build a tool") or mutation confirmation patterns ("yes", "confirm", "go ahead") following a prior assistant offer. These bypass the LLM entirely for speed.
4. **Mutation detection** — The `mutating` flag is set true only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit. This gates the approval workflow in `web.py`.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history never exceeds the model's token window. It operates on a **35% budget allocation** of the configured `CTX_LIMIT` (default 8192 tokens, so ~2867 tokens for history).

### Packing Logic (`pack_history_for_ctx`)

1. If a thread has a `summary` field, it's injected as a system message and its tokens are counted first.
2. Messages are walked **backwards** from most recent. Each message's estimated token cost (`len(text) // 4`) is added until the budget is exhausted.
3. The packed window (summary + recent messages) is returned in chronological order.

### Overflow Compaction (`compact_overflow_summary`)

When messages drop out of the active window, they're not lost. The `compact_overflow_summary()` function:

1. Takes the existing summary plus up to 8 overflow messages (truncated to 400 chars each).
2. Sends them to `qwen2.5-3b-instruct` with a prompt to merge key technical decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words.
3. Returns the new summary, which persists in the thread object for future packing cycles.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the Qdrant vector store synchronized with canonical Git repositories. It runs as a registered tool callable by Raphael.

### Data Flow

1. **Source collection** — Scans `~/homelab-iac` and `~/lab-runner` for files with extensions `.md`, `.yaml`, `.yml`, `.py`. Skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
2. **Change detection** — Each file's SHA-256 hash (first 16 chars) is compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are queued for indexing.
3. **Batch upsert** — Changed documents are sent in batches of 15 to the RAG node's `/index` endpoint (configured via `RAG_URL` in `config.py`). The first batch includes a `reset: true` flag if a full rebuild was requested.
4. **Cache update** — After successful upsert, the hash cache is rewritten with all current file hashes.

### Key Configuration

| Parameter | Value |
|-----------|-------|
| Allowed extensions | `.md`, `.yaml`, `.yml`, `.py` |
| Batch size | 15 documents |
| Hash cache path | `~/.cache/raphael_rag_hashes.json` |
| Index endpoint | `{RAG_URL}/index` |

---

## 5. Wiring in `web.py`

All four subsystems are imported and orchestrated in the main FastAPI application:

```python
from router_triage import classify_tier
from capability_gate import evaluate_capability_gate
from history_budget import pack_history_for_ctx, compact_overflow_summary
```

The request lifecycle in the `/api/chat` endpoint follows this sequence:

1. **Triage** — `classify_tier(prompt)` selects the model tier.
2. **Capability gate** — `evaluate_capability_gate(prompt, prev_assistant, prev_user)` determines intent and tool

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:44 AM EST.*
