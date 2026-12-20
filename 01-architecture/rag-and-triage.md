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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all logic:

| Mention | Tier |
|---------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** Hard-coded trigger lists catch common patterns before any model call:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`.
- **CHAT heuristic:** ≤ 4 words with no known host/file targets → CHAT.
- **CODE triggers:** `hardware`, `status`, `scan`, `check`, `deploy`, `git`, `rag`, `wiki`, `log`, `restart`, `gpu`, `service`, `node`, etc.

**Layer 3 — Model inference.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. A 2.5-second timeout applies.

**Fallback.** If the model call fails or returns an unrecognised word, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, `capability_gate.py` evaluates whether the prompt needs **live cluster data** or is purely conceptual. It produces a JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No live data needed |
| `intent` | `ACTION_AVAILABLE` | Tool exists to handle it |
| `intent` | `ACTION_MISSING` | No tool can do it |
| `mutating` | `true`/`false` | Write/deploy/delete requested |
| `matched_tools` | list | Candidate tool names |

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scorer against the `REGISTRY` tool table. It extracts stemmed words (first 5 chars for words ≥ 6 chars), strips stop words, and scores each tool's name and description. Current-prompt stems score 3× (name match) or 2× (description match); context stems score 1×. The top 8 candidates are passed to the model.

**Hard-coded shortcuts** bypass the model for known patterns — e.g., prompts containing `lesson`, `oom`, `incident`, or `root cause` immediately match `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) and tool-creation cues (`make a tool`, `scaffold a tool`) are also detected from prior assistant/user turns.

The model call uses the same `ROUTER_URL` and `qwen2.5-3b-instruct` model, with a `GATE_PROMPT` system message enforcing strict JSON output.

### sync_rag.py — Vector Index Pipeline

`sync_rag.py` rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` repo | `~/homelab-iac` (local) |
| `lab-runner` repo | `~/lab-runner` (local) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is **redacted** via `redact_text()` before indexing.

**Incremental sync** uses a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or new/deleted files) are sent to the `RAG_URL/index` endpoint. A `reset=True` flag forces a full rebuild. Deleted files are detected by comparing previous hashes against the current file set.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within model context windows. `runner.py` is the final dispatcher — it receives the triage tier, capability gate verdict, and budgeted context, then routes to the appropriate model endpoint or executes matched tools.

## 3. Deployment & Wiring

### Watched Files & Wiki Sync

The `_wiki_planner.py` module defines file watchers that trigger wiki regeneration when core pipeline files change:

- **Watched:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- **Source files for RAG context:** the same set plus `tools/sync_rag.py`

### Key Configuration Values

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `config.py` | Qdrant index endpoint |
| `WIKI_HOST` | `config.py` | SSH target for OtterWiki docs |
| `REGISTRY` | `tools/` | Tool name → metadata mapping |

### Ports & Endpoints

- **`ROUTER_URL`** — exposes `/chat/completions` and `/models` (OpenAI-compatible). Used by both triage and capability gate.
- **`RAG_URL`** — exposes `/index` for document upsert. Qdrant vector database.
- **SSH** — `WIKI_HOST` accessed via `run_ssh()` for wiki document collection.

### Telemetry

`telemetry_payload.py` tags nodes with `role_badge` — `CONTROL PL

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:14 PM EST.*
