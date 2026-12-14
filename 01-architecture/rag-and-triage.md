# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the **Tier-0 intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **VRAM isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

The pipeline flows through four sequential components:

1. **`router_triage.py`** — Classifies prompts into three tiers: **CHAT**, **CODE**, or **STRATEGY**.
2. **`capability_gate.py`** — Determines intent, matches candidate tools, and flags mutating operations.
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

This script classifies prompts using a **three-layer decision cascade**:

**Layer 1 — Explicit directives.** User-supplied `@` tags override all heuristics:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword heuristics.** Two trigger lists drive fast-path classification without any model call:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`
- **CHAT filter:** If the prompt is ≤ 4 words and contains no known hostnames or file extensions (e.g., `ai-master`, `z170n`, `.py`, `.yml`), it's classified CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, `list`, and others.

**Layer 3 — Model fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. If the model call fails or times out (2.5 s), the function falls back to STRATEGY if strategy triggers are present, otherwise CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires **live cluster actions** or is purely **reasoning**. It returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | Whether tools are needed and available |
| `matched_tools` | list of tool names | Tools from `REGISTRY` that can handle the request |
| `mutating` | `true` / `false` | Whether the action writes/deploys/deletes |
| `missing_capability` | string or `null` | What's needed if no tool matches |

**Candidate matching** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed words (first 5 chars for words ≥ 6) from the prompt and prior context, scores each tool in `REGISTRY` by name-match weight (3×) and description-match weight (2×), then returns the top 8 candidates.

**Special-case routing** is hardcoded for common patterns:

- Prompts mentioning `lesson`, `oom`, `status=9`, `incident`, or `root cause` auto-route to `rag_search`, `read_file`, and `grep_repo`.
- Prompts matching `create_tool` confirmation cues (`"yes"`, `"confirm"`, `"go ahead"`) are handled as staged tool creation flows.

The gate also queries `ROUTER_URL/models` to discover the active model ID at runtime, falling back to `qwen2.5-3b-instruct` if unreachable.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` repo | `~/homelab-iac` (local) |
| `lab-runner` repo | `~/lab-runner` (local) |
| OtterWiki (`wiki.home`) | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. `inventory.json` and `static/sw.js` are explicitly excluded.

**Incremental sync** uses a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run, only files whose content digest has changed (or that are new) are re-indexed. Deleted files are detected by comparing previous hash keys against the current set and issuing delete calls to Qdrant. A `reset=True` flag forces a full rebuild.

All document text passes through `redact_text()` before indexing, ensuring secrets are stripped from the vector store.

### history_budget.py & runner.py

`history_budget.py` manages the conversation context window, trimming older messages to stay within the model's token limit. `runner.py` is the top-level dispatcher that orchestrates triage → capability gate → model/tool execution, closing the loop.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for the architecture page:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

When any watched file changes, the wiki planner regenerates the `architecture/02-rag-and-triage.md` page, pulling in the latest source files and running a RAG query against: `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`.

### Key Endpoints & Config

| Config Key | Purpose |
|------------|---------|
| `ROUTER_URL` | OpenAI-compatible endpoint for 3B triage model |
| `RAG_URL` | Qdrant server URL for vector index operations |
| `WIKI_HOST` | SSH target for OtterWiki document collection |

The triage model is called with a **2.5-second timeout**; the capability gate model discovery uses a **2.0-second timeout**. Both fall back gracefully if the endpoint is unavailable.

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags each node with a `role_badge` of `"CONTROL PLANE"` or

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:07 AM EST.*
