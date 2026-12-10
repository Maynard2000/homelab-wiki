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
4. **Short-prompt heuristic** — ≤ 4 words with no known target identifiers (hostnames like `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, or file extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`) → CHAT
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "service", "node", "gpu", "display", "list" → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first tier keyword found.
7. **Final fallback** — If the LLM call fails or returns no tier, the function defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the **capability gate** determines whether the request requires live tool execution and whether matching tools exist. It returns a structured JSON verdict:

```json
{
  "intent": "REASONING" | "ACTION_AVAILABLE" | "ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "short phrase or null"
}
```

### Intent Categories

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — Any request to scan, audit, check, verify, inspect, read, or list live cluster state, inventory, files, repos, wiki, memory, web, or past chat history **and** a tool in `CANDIDATE_TOOLS` matches.
- **ACTION_MISSING** — User explicitly commands an external action or hardware control that no tool in `CANDIDATE_TOOLS` can perform.

### Tool Candidate Selection (`_top_candidates`)

The function scores every tool in `REGISTRY` against the prompt and prior context using stem-matching:

- Current-prompt word stems score **3 points** if found in the tool name, **2 points** in the description.
- Context-only stems score **1 point** each.
- Top 8 scored tools are returned as candidates.

### Mutating Detection

The `mutating` flag is set to `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit. The gate also detects `create_tool` workflows: if the previous assistant message offered to create a tool via `create_tool` and the user confirms ("yes", "confirm", "go ahead", etc.), the gate returns `ACTION_AVAILABLE` with `mutating: true`.

### Router Model Discovery

`_get_router_model()` queries `{ROUTER_URL}/models` to discover the active model ID, falling back to `"qwen2.5-3b-instruct"` on failure. This model is used for the gate's own classification prompt.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the active model's token window. It operates in two phases:

### Packing (`pack_history_for_ctx`)

- **Budget allocation**: 35% of `active_ctx_limit` is reserved for history.
- **Summary injection**: If the thread has a `summary`, it is prepended as a system message.
- **Recent-first packing**: Messages are walked in reverse chronological order. Each message's estimated token cost (`len(text) // 4`) is added until the budget is exhausted. The function returns the summary plus the most recent messages that fit.

### Overflow Compaction (`compact_overflow_summary`)

When messages are dropped from the active window, `compact_overflow_summary` merges them into the existing summary:

- Takes the last 8 overflow messages (truncated to 400 chars each).
- Sends a prompt to `qwen2.5-3b-instruct` asking it to merge key technical decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words.
- `max_tokens: 260`, `temperature: 0.1`.
- Falls back to the existing summary if the LLM call fails.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the Qdrant vector store in sync with canonical Git repositories. It runs as a registered tool and supports both full resets and incremental updates.

### Data Flow

1. **Source collection** — Scans `~/homelab-iac` and `~/lab-runner` for files with extensions `.md`, `.yaml`, `.yml`, `.py`. Skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Also skips `inventory.json` and `static/sw.js`.
2. **Hash-based diffing** — Each file's SHA-256 digest (first 16 hex chars) is compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are queued for indexing.
3. **Batch upsert** — Changed documents are sent in batches of 15 to `{RAG_URL}/index` via POST. The first batch includes `reset: true` if a full reset was requested.
4. **Cache update** — After successful indexing, the hash cache is rewritten with the new digests.

### Node Labeling

`_rag_node_label()` resolves the RAG host's IP against `~/lab-runner/inventory.json` to produce a human-readable `hostname (IP)` label for status messages.

---

## 5. Wiring & Data Flow Summary

All four subsystems are imported and orchestrated in `web.py` (the FastAPI application):

```python
from router_triage import classify

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:30 AM EST.*
