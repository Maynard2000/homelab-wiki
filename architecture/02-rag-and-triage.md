# Tier-0 Capability Gate, Context Budget & RAG Pipeline

## Overview

Raphael's request-handling architecture rests on four tightly coupled subsystems: the **tier triage classifier**, the **capability gate**, the **context budget manager**, and an **incremental RAG indexing pipeline**. Together they ensure every user prompt is routed to the right model tier, gated for tool availability, kept within token limits, and grounded in the latest knowledge base. This deep-dive explains what each component does, how it is wired, and how data flows between them.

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
4. **Short-prompt heuristic** — If the prompt is ≤ 4 words and contains no known target identifiers (hostnames, file extensions like `.py`, `.yml`, `.md`), it defaults to CHAT
5. **Tool keyword triggers** — "hardware", "status", "health", "rag", "wiki", "deploy", "git", "service", "node", "gpu", etc. → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.
7. **Final fallback** — If the LLM call fails, the function re-checks strategy triggers; defaults to STRATEGY if found, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

### What It Does

After tier assignment, the capability gate determines whether the request needs **live cluster data or tool execution** and whether a registered tool can satisfy it. It returns a structured JSON verdict:

- **REASONING** — No tool needed; pure knowledge or chat.
- **ACTION_AVAILABLE** — A tool in the registry can handle this request.
- **ACTION_MISSING** — The request needs an action no registered tool can perform.

It also flags `mutating: true` when the user explicitly asks to write, deploy, restart, delete, or commit.

### How It Works

1. **`create_tool` fast-path** — If the user says "make a tool" / "create a tool" (or confirms a prior offer), and `create_tool` exists in the registry, it immediately returns `ACTION_AVAILABLE` with `mutating: true`.
2. **Coding cue detection** — Phrases like "how would I", "bare metal", "arduino", "esp32", "pwm", "uart" are detected and routed to REASONING (no live data needed).
3. **Candidate tool scoring** — `_top_candidates()` performs stem-based keyword matching against the tool registry (`REGISTRY`). Current-prompt words score 3× if found in a tool name, 2× in its description. Context words score 1×. The top 6 candidates are selected.
4. **LLM classification** — The prompt plus candidate tool list is sent to the router model with a strict JSON output schema. The model returns `intent`, `matched_tools`, `mutating`, and `missing_capability`.

---

## 3. Context Budget Manager (`history_budget.py`)

### What It Does

Manages the conversation history window to stay within the model's context limit (default `CTX_LIMIT = 8192` tokens). It allocates **35% of the context limit** to packed history, ensuring room for the system prompt, RAG context, and the model's response.

### Key Functions

- **`est_tokens(text)`** — Estimates token count as `len(text) // 4` (minimum 1).
- **`pack_history_for_ctx(thread, active_ctx_limit)`** — Walks messages in reverse from the most recent, accumulating until the budget is exhausted. Prepends a system message containing the thread's `summary` if one exists.
- **`compact_overflow_summary(existing_summary, overflow_msgs)`** — When messages drop out of the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` with a prompt to merge key technical decisions, hostnames, file paths, and outcomes into a concise bullet summary under 180 words. This summary persists in the thread object and is re-injected on subsequent turns.

---

## 4. RAG Indexing Pipeline (`sync_rag.py` + Qdrant on AGX Orin)

### What It Does

The `sync_rag` tool incrementally updates a Qdrant vector database hosted on the AGX Orin node. It scans canonical Git repositories (`homelab-iac` and `lab-runner`), hashes each file's content, and only re-indexes files whose SHA-256 digest has changed since the last sync.

### Deployment

The Qdrant container is deployed via the Ansible playbook `deploy-orin-rag.yml`:

| Component | Detail |
|-----------|--------|
| Host | `agx-orin` |
| Container name | `raphael-qdrant` |
| Qdrant port | `6333` |
| RAG API port | `8002` |
| Storage path | `/opt/raphael-rag/qdrant_storage` |
| Restart policy | `unless-stopped` |

### Sync Logic

1. **File collection** — `_collect_repo_docs()` walks both repos, filtering to `.md`, `.yaml`, `.yml`, `.py` files. It skips `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` directories.
2. **Hash comparison** — Each file's content is SHA-256 hashed (first 16 hex chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. Only files with changed digests are queued for indexing.
3. **Batch upsert** — Changed documents are sent in batches of 15 to the RAG server's `/index` endpoint (`POST` with JSON body `{"docs": [...], "reset": bool}`). The server handles embedding and upsertion into Qdrant.
4. **Cache update** — After successful sync, the hash cache is rewritten with the new digests.

---

## 5. How It All Wires Together

The FastAPI web server (`web.py`) orchestrates the full pipeline:

1. User prompt arrives at `/api/chat`
2. `classify_tier()` assigns CHAT/CODE/STRATEGY
3. `evaluate_capability_gate()` determines if tools are needed
4. `pack_history_for_ctx()` assembles the conversation window within budget
5. If RAG grounding is needed, the Qdrant vector store on `agx-orin`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:00 AM EST.*
