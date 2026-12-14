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

**Layer 2 — Keyword heuristics.** Two trigger lists fire before any model call:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **CHAT filter:** Short prompts (≤ 4 words) with no known host or file-extension targets are classified CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `node`, `gpu`, `list`, and others.

**Layer 3 — Model fallback.** If no heuristic matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true/false,
  "missing_capability": "description or null"
}
```

**Intent logic:**

- **REASONING** — Purely conceptual questions needing no live cluster data, repo scan, or history lookup.
- **ACTION_AVAILABLE** — Request requires inspecting live state *and* a matching tool exists in the registry.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Candidate matching** (`_top_candidates`) uses a lightweight TF-style scorer: it extracts stemmed words (first 5 chars for words ≥ 6 chars) from the prompt and context, scores each tool by name/description overlap, and returns the top 8 candidates.

**Special-case overrides** fire before the model call:

- Prompts containing `lesson`, `oom`, `status=9`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, `grep_repo`.
- Create-tool confirmation flows (`"yes"`, `"confirm"`, `"stage it"`) are detected via `prev_assistant` context.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The gate model is resolved dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or new/deleted files) are re-indexed. A `reset=True` flag forces a full rebuild.

**Filtering rules:**

- Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`.
- Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- Skipped files: `inventory.json`, `static/sw.js`.
- All text passes through `redact_text()` before indexing.

The index endpoint is `RAG_URL/index`. The RAG node label is resolved from `inventory.json` by matching the `RAG_URL` hostname.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module watches the core pipeline files for changes and triggers wiki page regeneration:

**Watched files:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`.

The planner maps wiki slugs to source files and RAG queries. The architecture page (`architecture/02-rag-and-triage.md`) pulls from all six pipeline files plus `history_budget.py` and `web.py`.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `sync_rag.py` | Qdrant index endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki repo |

All three are imported from `config.py`. The router URL must expose `/models` and `/chat/completions` endpoints. The RAG URL must accept POST requests to `/index`.

### Telemetry

The `telemetry_payload.py` module tags the master node with `role_badge: "CONTROL PLANE"` and worker nodes with `"WORKER"`, providing runtime role identification for the 3-tier architecture.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The lightweight routing/triage layer that runs before any heavy model

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:56 AM EST.*
