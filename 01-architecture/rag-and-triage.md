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

**Layer 2 — Keyword triggers.** A set of `strat_triggers` (e.g., *architect*, *refactor*, *ansible*, *playbook*, *systemd*) forces STRATEGY. A set of `tool_triggers` (e.g., *hardware*, *status*, *scan*, *deploy*, *git*, *gpu*) forces CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens=6`, `temperature=0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call fails or returns nothing, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It uses a **structured JSON prompt** (`GATE_PROMPT`) that instructs the 3B model to return:

- **`intent`**: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools match), or `ACTION_MISSING` (no tool can fulfill).
- **`matched_tools`**: list of tool names from the registry.
- **`mutating`**: `true` only for write/edit/deploy/delete operations.
- **`missing_capability`**: short phrase describing the gap.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed words from the prompt and prior context, scores each tool in `REGISTRY` by name/description overlap, and returns the top 8 candidates. This avoids sending the full registry to the LLM.

**Hardcoded shortcuts** bypass the LLM for known patterns — e.g., prompts mentioning *lesson*, *OOM*, *incident*, or *root cause* immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (*yes*, *confirm*, *go ahead*) and tool-creation cues (*make a tool*, *scaffold a tool*) are also handled deterministically.

The router model name is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| OtterWiki | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is **redacted** via `redact_text()` before indexing.

Incremental sync uses a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`). Only files whose digest changed are re-indexed; stale entries (deleted files) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

The RAG endpoint is configured via `RAG_URL` in `config.py`, and the index is pushed to `{RAG_URL}/index`.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the tier, intent, and matched tools, then routes the prompt to the appropriate model endpoint or executes tool calls in a loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Config Key | Protocol |
|---------|-----------|----------|
| Router (3B) | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant (RAG) | `RAG_URL` | HTTP (`/index`) |
| OtterWiki | `WIKI_HOST` | SSH |

All URLs are defined in `config.py`. The router endpoint must expose `/chat/completions` and `/models`.

### Wiki Planner Watch Files

The `_wiki_planner.py` module tracks file changes to trigger wiki regeneration. Key watched files for this subsystem:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`
- `tools/` directory (for registry changes)

### Tool Registry Integration

`capability_gate.py` imports `REGISTRY` from `tools/__init__.py`. Each tool entry provides a `desc` field used for candidate matching. Adding a new tool to the registry automatically makes it available for capability gate evaluation — no changes to the gate logic are needed.

### Telemetry

`telemetry_payload.py` tags nodes with a `role_badge` of `CONTROL PLANE` (master) or `WORKER`, aligning with the 3-tier architecture where the control plane runs the lightweight routing model.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where a model retrieves relevant documents from a vector store before generating an answer, grounding responses in real data. |
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory so large models aren't competing for space. |
| **TF-style scoring** | Term Frequency scoring — a simple relevance

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:58 PM EST.*
