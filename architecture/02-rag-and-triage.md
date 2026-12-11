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
5. **Tool keyword triggers** — "hardware", "ram", "status", "scan", "check", "restart", "deploy", "git", "service", "gpu", "rag", "wiki", "log", etc. → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens=6`, `temperature=0.0`. The model replies with a single word.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the **capability gate** determines whether the request requires live tool execution and whether those tools are available. It returns a structured JSON verdict:

```json
{"intent": "REASONING" | "ACTION_AVAILABLE" | "ACTION_MISSING",
 "matched_tools": ["tool_name"],
 "mutating": bool,
 "missing_capability": "short phrase or null"}
```

### Intent Categories

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — User requests a scan, audit, check, verify, inspect, read, or list of live state AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an external action or hardware control that no registered tool can perform.

### Key Mechanics

- **`_top_candidates(prompt, context, k=8)`** — Scores every tool in `REGISTRY` against stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and prior context (weight 1). Returns the top 8 candidates.
- **`evaluate_capability_gate()`** — Checks for explicit tool-creation cues ("make a tool", "create a tool", "scaffold a tool") and confirmation cues ("yes", "confirm", "go ahead") against prior assistant messages offering `create_tool`. If matched, short-circuits to `ACTION_AVAILABLE` with `mutating: True`.
- **Mutating flag** — Set to `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.
- **Router model discovery** — `_get_router_model()` queries `ROUTER_URL/models` to dynamically resolve the active model ID, falling back to `qwen2.5-3b-instruct`.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history fits within the model's active context window. It is critical for maintaining coherent multi-turn sessions without exceeding token limits.

### Core Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 3` (minimum 1). A fast heuristic that avoids tokenizer overhead.
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates **32% of `active_ctx_limit`** to history. It first inserts the `rolling_summary` (or `summary`) as a system message, then walks messages in reverse chronological order, packing them until the budget is exhausted. Returns a packed message list ready for the LLM call.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages (truncated to 400 chars each) are sent to `qwen2.5-3b-instruct` with a prompt to merge key technical decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words (`max_tokens=260`, `temperature=0.1`). The result replaces the existing summary.

### Data Flow

```
Thread messages → pack_history_for_ctx() → packed context
                    ↓ (overflow)
              compact_overflow_summary() → rolling_summary updated
```

The `CTX_LIMIT` environment variable (default `8192`) sets the global context ceiling. The `active_ctx_limit` parameter is passed dynamically, allowing per-request adjustment based on the target model's capabilities.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the vector store grounded in canonical Git files. It performs **incremental updates** by hashing file contents and skipping unchanged documents.

### Source Repositories

| Source | Path | Allowed Extensions |
|--------|------|--------------------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |

### Skip Rules

Directories containing `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, or `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.

### Incremental Sync Logic

1. **Collect** — `_collect_repo_docs()` walks both repos, reads each eligible file, and returns a list of `{source, path, text}` dicts.
2. **Hash & Diff** — Each document is hashed with SHA-256 (first 16 hex chars). The hash cache at `~/.cache/raphael_rag_hashes.json` is compared; only changed or new files are queued for indexing.
3. **Batch Upsert** — Changed docs are sent in batches of 15 to `RAG_URL/index` via POST. The first batch includes `reset: true` if a full reset was requested.
4. **Cache Update** — After successful sync, the hash cache is written with the new digests.

### Node Labeling

`_rag_node_label()` resolves the RAG host's IP against `~/lab-runner/inventory.json

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:06 PM EST.*
