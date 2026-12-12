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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "restart", "deploy", "git", "rag", "wiki", "service", "gpu", etc. → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens=6` and `temperature=0.0`. The model replies with a single word: CHAT, CODE, or STRATEGY.
7. **Default** — If the LLM call fails, falls back to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the **capability gate** determines whether the request requires live tools (SSH, file reads, RAG search, wiki queries) or is purely reasoning. It returns a structured JSON verdict:

- **REASONING** — No live cluster data needed; pure conceptual or standalone coding help.
- **ACTION_AVAILABLE** — The request needs live data *and* a matching tool exists in the `REGISTRY`.
- **ACTION_MISSING** — The user wants something no registered tool can do (e.g., physical hardware control).

### How It Works

1. **Candidate tool selection** — `_top_candidates()` scores every tool in `REGISTRY` against the prompt and prior context using stem-matching (5-char prefixes). The top 8 candidates are passed to the LLM.
2. **LLM classification** — A structured prompt asks the router model to output strict JSON with `intent`, `matched_tools`, `mutating` (write/deploy/delete), and `missing_capability`.
3. **Fast-path shortcuts** — Certain keyword patterns bypass the LLM entirely:
   - "lesson", "oom", "incident", "root cause" → auto-match `rag_search`, `read_file`, `grep_repo`
   - "curate_wiki" triggers → auto-match wiki tools
   - Tool creation confirmation cues ("yes", "confirm", "go ahead") → auto-match `create_tool`

The `mutating` flag is critical: it triggers the **harness state machine** (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) and requires user approval before any write operation executes.

---

## 3. Context Budget Manager (`history_budget.py`)

Every LLM call has a finite context window (default `CTX_LIMIT=8192` tokens). The budget manager ensures conversation history never overflows:

- **`pack_history_for_ctx()`** — Allocates 32% of the context limit to history. It packs the rolling summary first, then fills backward from the most recent messages until the budget is exhausted.
- **`compact_overflow_summary()`** — When messages fall outside the active window, the oldest 8 are summarized by `qwen2.5-3b-instruct` into a concise bullet summary (≤ 180 words), preserving hostnames, file paths, and technical decisions.

Token estimation uses a simple heuristic: `len(text) // 3`.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the vector database (Qdrant) synchronized with the latest documentation:

### Sources

| Source | Location | Content |
|--------|----------|---------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | All `.md` files in repo |

### Incremental Sync Logic

1. **Hash cache** — Each document's SHA-256 digest (first 16 chars) is stored in `~/.cache/raphael_rag_hashes.json`.
2. **Delta detection** — Only documents whose hash changed are re-indexed. Deleted files (present in cache but not on disk) are sent as delete commands to Qdrant.
3. **Skip rules** — `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage` directories are excluded. `inventory.json` and `static/sw.js` are also skipped.
4. **Secret redaction** — All text passes through `redact_text()` before indexing to prevent credential leakage into embeddings.

---

## 5. Wiring & Data Flow

```
User Prompt
    │
    ▼
router_triage.classify_tier()  ──►  CHAT / CODE / STRATEGY
    │
    ▼
capability_gate.evaluate_capability_gate()  ──►  REASONING / ACTION_AVAILABLE / ACTION_MISSING
    │
    ▼
history_budget.pack_history_for_ctx()  ──►  Packed message array within token budget
    │
    ▼
web.py (FastAPI)  ──►  LLM inference via OpenAI-compatible client
    │
    ▼
Response + optional tool execution (harness state machine)
```

All components run inside the `lab-runner` process on the control plane node. The FastAPI app (`web.py`) listens on port **8090** (`RAPHAEL_WEB_PORT`). The router model is discovered dynamically via `{ROUTER_URL}/models`. The CLI (`runner.py`) posts to `/api/chat` and polls `/api/tasks/{task_id}` for async tool execution results.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| RAG | Retrieval-Augmented Generation | Grounds LLM responses in real homelab docs via Qdrant vector search |
| IaC | Infrastructure as Code | The `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:54 AM EST.*
