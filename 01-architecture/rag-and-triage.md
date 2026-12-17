# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the **Tier-0 intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **VRAM isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

The pipeline flows through four sequential components:

1. **`router_triage.py`** — Classifies prompts into three tiers: **CHAT**, **CODE**, or **STRATEGY**.
2. **`capability_gate.py`** — Determines intent (`REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING`), matches candidate tools from the registry, and flags mutating operations.
3. **`history_budget.py`** — Manages context window size to stay within token limits.
4. **`runner.py`** — Dispatches the prompt to the appropriate model or tool.

A parallel **RAG pipeline** (`sync_rag.py` → Qdrant) maintains a vector index of homelab documentation, wiki pages, and repo files, enabling `rag_search` tool calls for grounded answers.

### Key Design Decisions

| Component | Model | Purpose |
|-----------|-------|---------|
| Triage | `qwen2.5-3b-instruct` | Fast tier classification |
| Capability Gate | `qwen2.5-3b-instruct` | Intent + tool matching |
| Reasoning | 14B / 32B+ (routed) | Task execution |

Both `router_triage.py` and `capability_gate.py` share the `ROUTER_URL` endpoint, which is OpenAI-compatible (`/chat/completions` and `/models`). This minimizes routing overhead by reusing a single lightweight model instance.

## 2. Configuration & Components

### router_triage.py — Tier Classification

This script classifies prompts using a **multi-layer decision cascade**:

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call fails or times out (2.5 s), a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It uses a **structured JSON prompt** (`GATE_PROMPT`) that instructs the 3B model to return:

```json
{"intent": "REASONING|ACTION_AVAILABLE|ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

**Intent categories:**

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live data.
- **ACTION_AVAILABLE** — Request to scan, audit, check, or inspect live state *and* a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The function `_top_candidates()` performs a lightweight **stem-based keyword match** against the tool registry (`REGISTRY`). It extracts meaningful words (≥ 3 chars, stop-word filtered), stems them to 5 characters, and scores each tool's name + description. The top 8 candidates are passed to the LLM for final intent classification.

**Hardcoded fast-paths** bypass the LLM for common patterns: incident/root-cause queries auto-match `rag_search`, `read_file`, `grep_repo`; wiki curation queries auto-match `curate_wiki`; tool-creation confirmations are detected via cue phrases in the previous assistant message.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Location | Content |
|--------|----------|---------|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `WIKI_HOST` via SSH | `.md` files |

Incremental updates use a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`). Only files whose digest changed are re-indexed; stale entries (deleted files) are removed. The `reset` flag forces a full rebuild. Sensitive content is redacted via `redact_text()` before indexing.

### _wiki_planner.py — Wiki Page Sync

The wiki planner maps wiki slugs to source files and RAG queries. For this page (`architecture/02-rag-and-triage.md`), it watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`, pulling context from those files and querying RAG for `capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + index |
| `WIKI_HOST` | SSH | OtterWiki repo access |

`ROUTER_URL` exposes `/models` (model discovery) and `/chat/completions` (inference). `RAG_URL` exposes `/index` for document upsert.

### File Watch & Reload

The `_wiki_planner.py` configuration defines a `watch` list for each wiki page. When any watched file changes, the planner triggers a re-sync of the corresponding wiki page and RAG index update. Key watched paths include:

- `capability_gate.py`, `router_triage.py`, `history_budget.py` — core pipeline
- `runner.py`, `web.py` — dispatch and web interface
- `tools/sync_rag.py` — RAG sync logic
- `tools/` directory — tool registry changes

### Telemetry

The `telemetry_payload.py` module tags each node with a `role_badge` — **CONTROL PLANE** for the master node, **WORKER** for others — providing operational visibility into which tier-0 components run where.

### Execution Flow Summary

```
User Prompt
  → router_triage.classify_tier()     [CHAT | CODE | STRATEGY]
  → capability_gate.evaluate_capability_gate()  [intent + tools]
  → history_budget (trim context)
  → runner.py dispatch to model/tool
  → (optional) rag_search via Qdrant
```

All routing decisions complete within ~2–3 seconds using the 3B model, keeping the larger models free for substantive work.

## Learning Corner: Acronyms (

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:14 AM EST.*
