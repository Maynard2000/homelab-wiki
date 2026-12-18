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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE. Short prompts (≤ 4 words) with no known host or file target default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns a single word: CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call fails or times out (2.5 s), a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It uses a **structured JSON prompt** (`GATE_PROMPT`) that instructs the 3B model to return:

```json
{"intent": "REASONING|ACTION_AVAILABLE|ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

**Intent categories:**

- **REASONING** — Pure conceptual, math, or standalone coding help needing no live data.
- **ACTION_AVAILABLE** — Request to scan, audit, check, or read live state where a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The function `_top_candidates()` performs **stem-based keyword scoring** against the tool registry (`REGISTRY`), matching up to 8 candidates by comparing prompt and context word stems against tool names and descriptions. This pre-filters the registry before the LLM call, keeping the prompt compact.

**Hardcoded fast-paths** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `status=9`, `root cause`) auto-route to `rag_search`, `read_file`, and `grep_repo`. Tool-creation cues (`make a tool`, `scaffold a tool`) and confirmation phrases (`yes`, `confirm`, `go ahead`) are also handled deterministically.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Content |
|--------|------|---------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | Remote via SSH | All `.md` files |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed since the last run are re-indexed. Stale entries (files deleted or renamed) are detected and removed. A `reset=True` flag forces a full rebuild.

Files are **redacted** via `redact_text()` before indexing to prevent secrets from entering the vector store. Skipped directories include `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, and `qdrant_storage`.

Wiki documents are fetched over SSH from `WIKI_HOST` at `/opt/otterwiki/app-data/repository`, using `run_ssh()` with a 12-second timeout.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the triage tier, capability gate result, and budgeted context, then routes to the appropriate model endpoint or tool execution loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + index |
| `WIKI_HOST` | SSH | OtterWiki doc retrieval |

All three are defined in `config.py` and consumed by the pipeline scripts.

### Wiki Planner Integration

The `_wiki_planner.py` module watches the core pipeline files (`capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`) for changes. When any watched file is modified, the planner regenerates the corresponding wiki page (`architecture/02-rag-and-triage.md`) using RAG queries against the live codebase, ensuring documentation stays in sync with implementation.

### Telemetry

The `telemetry_payload.py` module tags nodes with `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational context that the capability gate can reference when determining whether an action should be executed locally or delegated.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt so the

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:14 PM EST.*
