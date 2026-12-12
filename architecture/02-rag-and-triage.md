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
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens=6` and `temperature=0.0`. The model replies with a single word.
7. **Default** — If the LLM call fails, falls back to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After triage, the **capability gate** determines whether the request requires live tools and whether those tools are available. It returns a structured JSON verdict:

- **REASONING** — Purely conceptual; no live cluster data, repo scan, or file lookup needed.
- **ACTION_AVAILABLE** — The request needs live data *and* a matching tool exists in the registry.
- **ACTION_MISSING** — The user asks for something no registered tool can perform.

It also flags `mutating: true` when the user explicitly requests write, deploy, restart, delete, or commit operations.

### How It Works

1. **Fast-path heuristics** — Hard-coded cue detection for tool creation flows (`"make a tool"`, `"create a tool"`) and confirmation flows (`"yes"`, `"confirm"`, `"go ahead"`).
2. **RAG shortcut** — If `rag_search` is in the registry and the prompt mentions "lesson", "oom", "incident", or "root cause", it immediately returns `ACTION_AVAILABLE` with `rag_search`, `read_file`, and `grep_repo` as matched tools.
3. **Candidate scoring** — `_top_candidates()` performs stem-based keyword matching against the tool registry (`REGISTRY`), scoring each tool by name and description overlap with the prompt and prior context. Top 8 candidates are passed to the LLM.
4. **LLM classification** — The gate prompt is sent to the router model (discovered via `/models` endpoint, defaulting to `qwen2.5-3b-instruct`). The model returns strict JSON with intent, matched tools, mutating flag, and any missing capability.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history never exceeds the model's context window. It operates on a **32% budget allocation** of the active context limit (default `CTX_LIMIT=8192`, so ~2621 tokens for history).

### Packing Logic (`pack_history_for_ctx`)

1. **Rolling summary** — If a prior conversation summary exists, it's injected as a system message and its token cost is counted first.
2. **Recent messages** — Messages are walked in reverse (newest first) until the budget is exhausted. The packed list is then reversed back to chronological order.
3. **Token estimation** — `est_tokens()` uses a simple heuristic: `len(text) // 3`, which approximates token count for English text.

### Overflow Compaction (`compact_overflow_summary`)

When messages drop out of the active window, `compact_overflow_summary()` merges them into the existing rolling summary. It sends the last 8 overflow messages (truncated to 400 chars each) plus the existing summary to `qwen2.5-3b-instruct` with `max_tokens=260` and `temperature=0.1`, asking for a concise bullet summary under 180 words that preserves key technical decisions, hostnames, file paths, and outcomes.

---

## 4. Incremental RAG Pipeline (`sync_rag.py`)

The RAG pipeline keeps the **Qdrant** vector database in sync with three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

### Incremental Sync Logic

1. **Document collection** — `_collect_repo_docs()` walks each repo, filtering to `.md`, `.yaml`, `.yml`, `.py` files while skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Wiki docs are fetched via SSH from `WIKI_HOST` at `/opt/otterwiki/app-data/repository`.
2. **Hash-based diffing** — Each document's SHA-256 hash (first 16 chars) is compared against a cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new documents are queued for indexing.
3. **Deletion detection** — Stale keys (present in the previous hash cache but absent from the current scan) are sent as deleted document paths to Qdrant, ensuring removed files don't pollute search results.
4. **Secret redaction** — All document text passes through `redact_text()` before indexing, stripping secrets and credentials.
5. **Index push** — Changed documents are POSTed to `{RAG_URL}/index` for embedding and storage in Qdrant.

---

## 5. Wiring & Data Flow

The full request pipeline in `web.py` (FastAPI, port 8090) orchestrates these components:

1. **User prompt** arrives at `/api/chat` → `classify_tier()` selects the model tier.
2. **Capability gate** evaluates tool availability → if `ACTION_AVAILABLE`, tools are invoked; if `ACTION_MISSING`, the user is informed.
3. **Context budget** packs thread history within the 32% allocation → overflow is compacted into a rolling summary.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:40 PM EST.*
