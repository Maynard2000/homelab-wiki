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
5. **Tool keyword triggers** — "hardware", "ram", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "service", "node", "gpu", "list" → CODE
6. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6`, `temperature: 0.0`. Parses the single-word response.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the **capability gate** determines whether the request needs live tools or is purely reasoning. It returns a structured JSON verdict:

- **REASONING** — No live cluster data needed; the model can answer from its own weights.
- **ACTION_AVAILABLE** — The request requires scanning, auditing, reading files, or checking live state, AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — The user commands an action no registered tool can perform.

### Key Behaviors

- **Fast-path RAG routing**: If the prompt contains keywords like "lesson", "oom", "incident", "root cause", or "status=9", the gate immediately routes to `rag_search`, `read_file`, and `grep_repo` tools—bypassing the LLM classification call entirely.
- **Tool candidate scoring** (`_top_candidates`): Uses stem-matching against the tool registry. Current-prompt words score 3× in tool names, 2× in descriptions; context words score 1×. Top 8 candidates are passed to the gate LLM.
- **Mutation detection**: Sets `mutating: true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.
- **Create-tool flow**: Detects "make a tool" / "create a tool" cues and confirmation patterns from previous assistant messages to handle multi-turn tool scaffolding.

The gate calls the router's model (discovered via `/models` endpoint, defaults to `qwen2.5-3b-instruct`) with a structured prompt requesting strict JSON output.

---

## 3. Context Budget Manager (`history_budget.py`)

Long conversations exceed model context windows. The budget manager solves this with a **rolling summary + recent-message packing** strategy:

- **Budget allocation**: 32% of `CTX_LIMIT` (default 8192 tokens → ~2621 tokens for history) is allocated to conversation history.
- **Token estimation**: `est_tokens()` uses a simple heuristic: `len(text) // 3`.
- **Packing** (`pack_history_for_ctx`): Starts with the rolling summary as a system message, then fills backward from the most recent messages until the budget is exhausted.
- **Overflow compaction** (`compact_overflow_summary`): When messages drop out of the active window, the last 8 overflow messages are sent to `qwen2.5-3b-instruct` to merge into a concise bullet summary (≤ 180 words), preserving hostnames, file paths, and technical decisions.

---

## 4. RAG Indexing Pipeline (`tools/sync_rag.py`)

The RAG pipeline keeps a **Qdrant** vector database current with the homelab's documentation. It runs on every commit (via a background post-commit hook) and supports both full resets and incremental updates.

### Data Sources

| Source | Location | Content |
|--------|----------|---------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` files |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` files |
| OtterWiki | `wiki.home` (remote SSH) | All `.md` files in `/opt/otterwiki/app-data/repository` |

### Incremental Sync Logic

1. Collects all eligible documents from each source, redacting secrets via `redact_text()`.
2. Computes a SHA-256 hash (first 16 chars) per document.
3. Compares against `~/.cache/raphael_rag_hashes.json` from the previous run.
4. Only changed or new documents are sent to the Qdrant `/index` endpoint for re-embedding.
5. Skips directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.

### Wiki Collection

OtterWiki content is fetched over SSH from `WIKI_HOST`, executing a Python one-liner that walks the repository and outputs JSON. This ensures wiki pages are indexed alongside IaC and runner code.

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
Model Inference (tier-appropriate model via ROUTER_URL)
    │
    ▼
Tool Execution (if ACTION_AVAILABLE) ──► Response to User
```

All components run inside the **FastAPI** web server (`web.py`) on port **8090**. The `CTX_LIMIT` environment variable (default `8192`) controls the context window. The `ROUTER_URL` config points to the local inference router that fronts all model tiers.

---

## Learning Corner

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:18 PM EST.*
