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

**Layer 2 — Keyword triggers.** A tuple of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`) forces STRATEGY. A second tuple of tool keywords (`hardware`, `ram`, `status`, `health`, `scan`, `check`, `deploy`, `git`, `wiki`, `log`, `restart`, `gpu`, etc.) forces CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is scanned for the first occurrence of CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or returns nothing, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON dict:

- **`intent`** — `REASONING` (no live data needed), `ACTION_AVAILABLE` (a tool can help), or `ACTION_MISSING` (no tool exists for the request).
- **`matched_tools`** — Up to 8 candidate tool names ranked by keyword overlap.
- **`mutating`** — `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.
- **`missing_capability`** — Short phrase describing the gap, or `null`.

**Candidate matching** (`_top_candidates`) uses a lightweight TF-style scorer: it extracts stemmed words (first 5 chars for words ≥ 6 chars), strips stop words, and scores each tool's name and description. Current-prompt stems score 3× in the tool name and 2× in the description; context-only stems score 1×. The top 8 results are returned.

**Special-case shortcuts** bypass the LLM entirely:
- Incident keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`.
- Wiki curation keywords trigger `curate_wiki`.
- Tool-creation cues (`make a tool`, `scaffold a tool`, `new tool`) and confirmation phrases (`yes`, `confirm`, `go ahead`, `proceed`) are detected from prior assistant/user turns.

The router model is discovered dynamically via `GET {ROUTER_URL}/models`, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

### sync_rag.py — Vector Index Builder

This tool rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, and `qdrant_storage` are skipped. Each document is **redacted** via `redact_text()` before indexing.

Incremental sync uses a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`). Only files whose digest changed are re-indexed; stale entries (deleted files) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

The RAG endpoint is configured via `RAG_URL` in `config.py`, and the index is pushed to `{RAG_URL}/index`.

### history_budget.py — Context Window Management

Referenced by `_wiki_planner.py` and the runner pipeline, this module trims conversation history to fit within the model's token budget, ensuring the prompt + system message + history never exceeds the context limit.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for automatic wiki regeneration. The architecture page (`architecture/02-rag-and-triage.md`) watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

When any watched file changes, the planner re-generates the corresponding wiki page using the listed source files and a RAG query (`capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings`).

### Key Configuration Values

| Config Key | Role |
|------------|------|
| `ROUTER_URL` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | Qdrant vector store base URL |
| `WIKI_HOST` | SSH target for OtterWiki repo |

### Telemetry

The `telemetry_payload.py` module tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational context for monitoring.

### Data Flow Summary

```
User Prompt
  → router_triage.py (CHAT / CODE / STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (trim context)
  → runner.py (dispatch to model or tool)
  → sync_rag.py (keep Qdrant

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:09 AM EST.*
