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

**Layer 2 — Keyword triggers.** A `strat_triggers` tuple (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`) forces STRATEGY. A `tool_triggers` tuple (`hardware`, `ram`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `restart`, etc.) forces CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call fails or times out (2.5 s), a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt needs live cluster data or tool execution. It uses a **structured JSON prompt** (`GATE_PROMPT`) that instructs the 3B model to return:

```json
{"intent": "REASONING|ACTION_AVAILABLE|ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

**Intent classes:**

- **REASONING** — Purely conceptual; no live data needed.
- **ACTION_AVAILABLE** — Requires scanning, auditing, or reading live state, and a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring function: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context words (weight 1), then returns the top-8 tools from `REGISTRY`.

**Hard-coded fast paths** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected to handle multi-turn tool staging workflows.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is **redacted** via `redact_text()` before indexing.

Incremental updates use a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`). Only files whose digest changed since the last run are re-indexed. Stale entries (files deleted or renamed) are detected and removed. A `reset=True` flag forces a full rebuild.

The index endpoint is derived from `RAG_URL` (configured in `config.py`), and the wiki host is resolved via `WIKI_HOST` with SSH-based document collection using `run_ssh()`.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list alongside `runner.py` and `web.py`, this module ensures the conversation history sent to the reasoning model stays within the model's token limit, trimming older messages as needed.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **file-watch map** that triggers wiki regeneration when core pipeline files change:

- **Watched files:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- **Source files for context:** the same set plus `tools/` directory contents
- **RAG queries** are pre-defined per wiki slug (e.g., `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`) to pull relevant context during wiki generation.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compat endpoint for 3B model |
| `RAG_URL` | `sync_rag.py` | Qdrant index endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki docs |

### Telemetry

The `telemetry_payload.py` module tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — providing operational visibility into which tier is handling requests.

### Tool Registry Integration

The `REGISTRY` dictionary (imported from `tools`) is the single source of truth for all available tools. Both `_top_candidates()` in the capability gate and the `rag_search` fast-path reference it by name. Adding a new tool to `REGISTRY` automatically makes it eligible for capability-gate matching

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:25 AM EST.*
