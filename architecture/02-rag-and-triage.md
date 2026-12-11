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
5. **Tool keyword triggers** — "hardware", "ram", "status", "scan", "check", "wiki", "rag", "deploy", "git", "service", "gpu", etc. → CODE
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The model replies with a single word.
7. **Final fallback** — If the LLM call fails, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

---

## 2. Capability Gate (`capability_gate.py`)

After tier assignment, the **capability gate** determines whether the user's request can actually be fulfilled with the tools available on the target node. It classifies intent into one of three outcomes:

- **REASONING** — Purely conceptual; no live cluster data, files, or tools needed.
- **ACTION_AVAILABLE** — The request needs live data and a matching tool exists in the registry.
- **ACTION_MISSING** — The request requires an external action no registered tool can perform.

### How It Works

1. **Fast-path shortcuts** — Hard-coded keyword checks bypass the LLM for common patterns:
   - "curate the wiki" / "discover wiki" → immediately maps to `curate_wiki` tool.
   - "make a tool" / "create a tool" → maps to `create_tool` (if confirmed in prior assistant message).
2. **Candidate tool selection** — `_top_candidates()` scores all tools in `REGISTRY` against the prompt using stem-matching (5-char prefixes). Current-prompt stems score 3× in tool names, 2× in descriptions; context stems score 1×. Top 8 candidates are selected.
3. **LLM classification** — The gate prompt is sent to the router model (fetched from `/models`, defaults to `qwen2.5-3b-instruct`). The model returns strict JSON with `intent`, `matched_tools`, `mutating` flag, and `missing_capability`.

### Tier-Aware Tool Scoping

Recent commits introduced **lean scoped tools** on memory-constrained nodes. On `agx-orin` with 8K context, only a core subset of tools is presented to the model, reducing prefill latency and unified RAM pressure. On 64K nodes, the full static tool prefix is used. A `find_tool` meta-tool was added so the model can discover additional tools on demand even under lean scoping.

---

## 3. Context Budget Manager (`history_budget.py`)

The context budget manager ensures conversation history never exceeds the model's context window.

### Key Mechanics

- **Token estimation** — `est_tokens()` uses a simple heuristic: `len(text) // 3` (minimum 1).
- **Budget allocation** — History is capped at **32%** of the active context limit (`CTX_LIMIT`, default 8192 tokens). This leaves room for the system prompt, RAG context, and the model's response.
- **Packing strategy** — `pack_history_for_ctx()` starts with the rolling summary (if any), then packs recent messages backwards until the budget is exhausted.
- **Overflow compaction** — `compact_overflow_summary()` takes messages that fell out of the active window, sends them (last 8, truncated to 400 chars each) to `qwen2.5-3b-instruct`, and asks for a merged bullet summary under 180 words. This preserves key technical decisions, hostnames, and file paths.

---

## 4. RAG Indexing Pipeline (`sync_rag.py`)

The RAG pipeline keeps the vector store (Qdrant) in sync with canonical Git repositories.

### Data Flow

1. **Source collection** — Scans `~/homelab-iac` and `~/lab-runner` for `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
2. **Change detection** — Each file's SHA-256 hash (first 16 chars) is compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed.
3. **Batch upsert** — Changed docs are sent in batches of 15 to the Qdrant `/index` endpoint via `RAG_URL`. The first batch includes `reset: true` if a full rebuild is requested.
4. **Result** — Returns a summary of updated chunks and unchanged files.

---

## 5. Wiring in `web.py`

All four subsystems are imported and orchestrated in the main FastAPI application:

```python
from router_triage import classify_tier
from capability_gate import evaluate_capability_gate
from history_budget import pack_history_for_ctx, compact_overflow_summary
```

The `CTX_LIMIT` environment variable (default `8192`) controls the context window. The `ChatReq` model accepts `prompt`, `thread_id`, `target_node`, and `mode`. The `/api/chat` endpoint runs the full pipeline: triage → capability gate → history packing → model inference → response.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| RAG | Retrieval-Augmented Generation | Grounds model responses in canonical Git files via Qdrant vector search |
| TLA | Three-Letter Acronym | Abbreviation convention used throughout the homelab docs |
| IaC | Infrastructure as Code | The `homelab-iac` repo indexed by RAG contains all Ansible/playbook definitions |
| API | Application Programming Interface | All inter

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:56 PM EST.*
