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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "service", "node", "gpu", "display", "result", "list" → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.
7. **Hard fallback** — If the LLM call fails, the function re-checks strategy triggers and defaults to CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the **capability gate** determines whether the request can be fulfilled with available tools or requires pure reasoning. It returns a structured JSON verdict:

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

### Tool Candidate Selection

The `_top_candidates()` function scores all registered tools against the prompt and prior context using stem-matching:

- Current-prompt word stems score **3 points** if found in the tool name, **2 points** if found in the description.
- Context-only word stems score **1 point** if found in the tool name or description.
- Top **8** scored tools are returned as candidates.

### Mutating Detection

The gate flags `mutating: true` only when the user explicitly asks to **write, save, edit, restart, deploy, create, delete, or commit**. Special handling exists for `create_tool` workflows: if the previous assistant message offered to create a tool and the user confirms with cues like "yes", "confirm", "go ahead", or "do it", the gate returns `ACTION_AVAILABLE` with `mutating: true`.

### Router Model Discovery

The gate queries `{ROUTER_URL}/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's token window. It operates in two modes:

### Packing (`pack_history_for_ctx`)

- Allocates **35%** of `active_ctx_limit` to history (the remaining 65% is reserved for system prompt, RAG context, and completion).
- Token estimation uses `len(text) // 4` (a fast heuristic).
- If a **thread summary** exists, it is injected first as a system message.
- Messages are packed **newest-first** until the budget is exhausted.

### Overflow Compaction (`compact_overflow_summary`)

When messages drop out of the active window, they are compacted into a rolling summary:

- The last **8 overflow messages** (truncated to 400 chars each) are sent to `qwen2.5-3b-instruct` with a prompt instructing it to merge key technical decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words.
- `max_tokens: 260`, `temperature: 0.1`.
- If the LLM call fails, the existing summary is preserved unchanged.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the Qdrant vector store in sync with canonical Git repositories.

### Sources & Filtering

| Repo | Path | Allowed Extensions |
|------|------|--------------------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |

Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Skipped files: `inventory.json`, `static/sw.js`.

### Incremental Sync Logic

1. Each document's text is hashed with **SHA-256** (first 16 hex chars).
2. Hashes are cached in `~/.cache/raphael_rag_hashes.json`.
3. Only documents whose hash differs from the cache (or all docs on `reset=True`) are sent for indexing.
4. Documents are batched in groups of **15** and POSTed to `{RAG_URL}/index`.
5. The first batch carries `reset: true` if a full rebuild was requested.

### Node Labeling

The `_rag_node_label()` function resolves the RAG host's IP against `~/lab-runner/inventory.json` to produce a human-readable label like `hostname (IP)`.

---

## 5. Wiring & Data Flow

All four subsystems are imported and orchestrated in `web.py` (the FastAPI application):

```
User Prompt
    │

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:07 PM EST.*
