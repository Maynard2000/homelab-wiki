# Tier-0 Capability Gate, Context Budget & RAG Pipeline

## Overview

Raphael's request-handling architecture rests on three tightly coupled subsystems: the **tier triage classifier**, the **capability gate**, and the **context budget manager**, all feeding into an **incremental RAG indexing pipeline**. Together they ensure every user prompt is routed to the right model tier, gated for tool availability, kept within token limits, and grounded in the latest knowledge base. This deep-dive explains what each component does, how it is wired, and how data flows between them.

---

## 1. Tier Triage Classifier (`router_triage.py`)

### What It Does

The triage classifier is the first gate every incoming prompt passes through. It assigns exactly one tier—**CHAT**, **CODE**, or **STRATEGY**—which determines which downstream model handles the request.

| Tier | Target Model | Use Case |
|------|-------------|----------|
| CHAT | Qwen 2.5-3B (fast) | Greetings, acknowledgments, simple conversation |
| CODE | 14B / Tactician | Single-file scripts, shell commands, tool lookups, git ops |
| STRATEGY | 32B/35B / Strategist | Architecture, multi-file surgery, Ansible, root-cause diagnosis |

### Classification Logic (Ordered)

The `classify_tier()` function uses a cascading decision chain:

1. **Explicit mentions** — `@router`, `@3b` → CHAT; `@14b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY
2. **Prompt length** — ≥ 601 characters → STRATEGY (long prompts imply complexity)
3. **Strategy keyword triggers** — "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" → STRATEGY
4. **Short-prompt heuristic** — If the prompt is ≤ 4 words and contains no known target identifiers (hostnames like `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `pi4-worker-01`, `cluster`, `all`, or file extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`) → CHAT
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "discover", "service", "node", "gpu", "display", "result", "detail", "show", "output", "list" → CODE
6. **LLM fallback** — Sends the prompt to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` (max 6 tokens, temperature 0.0) with a system prompt instructing single-word classification. Parses the response for CHAT/CODE/STRATEGY.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

### What It Does

After triage assigns a tier, the capability gate determines whether the prompt requires **live cluster data or tools** and whether those tools actually exist. It returns a structured JSON verdict:

| Intent | Meaning |
|--------|---------|
| REASONING | No live data needed—pure knowledge/math/chat |
| ACTION_AVAILABLE | Needs cluster state, files, wiki, memory, or web AND a matching tool exists |
| ACTION_MISSING | Needs an external action no registered tool can perform |

The gate also flags `mutating: true` when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit—triggering an approval flow before execution.

### How It Works

1. **Coding-cue short-circuit** — If the prompt contains coding/educational cues ("how would i", "arduino", "pwm", "explain", "what is") but zero cluster cues ("node", "cluster", "inventory", "wiki", "pihole", "ansible", "docker", "memory"), it immediately returns `REASONING` without any LLM call.
2. **Candidate scoring** — `_top_candidates()` tokenizes the prompt, strips stopwords, and scores every tool in `REGISTRY` by stem-matching against tool names and descriptions. Returns the top 6 candidates.
3. **LLM classification** — Sends a structured prompt to the router model (`qwen2.5-3b-instruct` by default, discovered dynamically via `ROUTER_URL/models`) with `max_tokens: 90`, `temperature: 0.0`. The system prompt (`GATE_PROMPT`) instructs strict JSON output with `intent`, `matched_tools`, `mutating`, and `missing_capability` fields.
4. **Response parsing** — Extracts JSON from the LLM response; falls back to `REASONING` on parse failure.

---

## 3. Context Budget Manager (`history_budget.py`)

### What It Does

Manages the conversation history window to stay within the model's context limit. Two core functions:

- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Allocates 35% of the context limit to history. Injects a prior conversation summary (if one exists) as a system message, then packs recent user/assistant messages in reverse chronological order until the budget is exhausted.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` (max 260 tokens, temperature 0.1) to merge into a concise bullet summary under 180 words. Preserves key technical decisions, hostnames, file paths, and outcomes.

Token estimation uses a simple heuristic: `len(text) // 4`.

---

## 4. Incremental RAG Pipeline (`sync_rag.py`)

### What It Does

Keeps the Qdrant vector index on `orin-nano` (port 8002) in sync with canonical Git repositories (`homelab-iac` and `lab-runner`) using content-hash diffing.

### Data Flow

1. **Collect** — Walks both repos for `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
2. **Diff** — Computes SHA-256 hashes (first 16 chars) per file, compares against `~/.cache/raphael_rag_hashes.json`. Only changed or new files are queued.
3. **Upsert** — Sends changed docs in batches of 15 to `http://{ORIN_NANO_HOST}:8002/index` via POST. First batch includes `reset: true` if a full rebuild is requested.
4. **Persist** — Writes updated hash cache to disk for next incremental run.

---

## 5. Wiring in `web.py`

All subsystems are imported and orchestrated in the FastAPI application (`web.py`):

- `classify_tier` routes the prompt to the correct model tier
- `evaluate_capability_gate` determines tool availability and mutation flags
- `pack_history_for_ctx` and `compact_overflow_summary` manage context windows
- `CTX_LIMIT` defaults to 8192 tokens (configurable via env var)
- Thread state is persisted to `chat_threads.json` with a `.bak` fallback
- The CLI client (`runner.py`) hits `http://127.0.0.1:8090/api/chat` and polls `/api/tasks/{task_id}` for async tool execution results

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-08 11:34 PM EST.*
