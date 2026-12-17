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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything:

| Mention | Tier |
|---------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

**Layer 2 — Length heuristic.** Prompts ≥ 601 characters auto-escalate to STRATEGY.

**Layer 3 — Keyword triggers.** Two trigger sets are checked in order:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others — these map to CODE.

**Layer 4 — LLM fallback.** If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 5 — Default fallback.** If the LLM call fails or returns an unrecognised word, the script falls back to keyword matching and defaults to CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON decision:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name", ...],
  "mutating": true | false,
  "missing_capability": "short phrase or null"
}
```

**Intent rules:**

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Request to scan, audit, check, inspect, read, or list live state AND a matching tool exists in the registry.
- **ACTION_MISSING** — User commands an external action no tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed words (first 5 chars for words ≥ 6 chars) from the prompt and context, scores each tool by name/description match, and returns the top 8 candidates. This avoids expensive embedding lookups at the gate stage.

**Special-case shortcuts** exist for common patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` auto-route to `rag_search`, `read_file`, and `grep_repo`.

**Model discovery** (`_get_router_model`) queries `ROUTER_URL/models` at first call, caching the result. Falls back to `qwen2.5-3b-instruct` if unreachable.

### sync_rag.py — RAG Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

**Incremental sync** uses SHA-256 hashes (first 16 chars) cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys.

**File filtering:** Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. `inventory.json` and `static/sw.js` are explicitly excluded.

**Redaction:** All collected text passes through `redact_text()` before indexing, preventing secrets from entering the vector store.

The index endpoint is `{RAG_URL}/index`. The `reset` flag forces a full rebuild.

### history_budget.py & runner.py

`history_budget.py` manages the conversation context window, trimming older messages to stay within the model's token limit. `runner.py` is the final dispatch point — it receives the tier classification and gate decision, selects the appropriate model endpoint, and executes the prompt (potentially invoking matched tools in a loop).

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Config Key | Protocol |
|---------|-----------|----------|
| Router (3B model) | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant (vector DB) | `RAG_URL` | HTTP REST |
| OtterWiki | `WIKI_HOST` | SSH |

All URLs are defined in `config.py`. The router endpoint exposes `/chat/completions` and `/models`. Qdrant exposes `/index` for document upsert.

### Wiki Planner Integration

`_wiki_planner.py` defines which files to watch for each wiki page. The `architecture/02-rag-and-triage.md` page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

When any watched file changes, the planner triggers a wiki regeneration using the RAG query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"` to pull relevant context.

### Telemetry

`telemetry_payload.py` tags nodes with a

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:49 AM EST.*
