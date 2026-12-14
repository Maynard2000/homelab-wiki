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

**Layer 2 — Keyword heuristics.** Two trigger lists are checked in order:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `node`, `gpu`, and more.

Short prompts (≤ 4 words) that contain no known host or file-extension targets default to CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On timeout or failure, the function falls back to a keyword-only STRATEGY/CODE decision.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and produces a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name", ...],
  "mutating": true | false,
  "missing_capability": "description or null"
}
```

**Intent definitions:**

- **REASONING** — Purely conceptual; no live cluster data, repo scan, or history lookup needed.
- **ACTION_AVAILABLE** — User requests a live operation and a matching tool exists in the registry.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Candidate matching** uses a lightweight TF-style scorer (`_top_candidates`): it extracts stemmed words from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 tools by score.

**Special-case overrides** run before the LLM call:

- Prompts mentioning `lesson`, `oom`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`.
- Create-tool confirmation flows (`"yes"`, `"confirm"`, `"stage it"`) are detected via `prev_assistant` context.

The gate model is resolved dynamically from `ROUTER_URL/models`, defaulting to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `wiki.home` remote | SSH + Python collect |

**Incremental indexing** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or were deleted) are re-indexed. A `reset=True` flag forces a full rebuild.

**File filtering:**

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Explicitly excluded:** `inventory.json`, `static/sw.js`

All collected text passes through `redact_text()` before indexing to strip secrets. Wiki documents are fetched via `run_ssh()` to the `WIKI_HOST`, executing a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files.

The Qdrant endpoint is configured via `RAG_URL` in `config.py`, with the index endpoint at `{RAG_URL}/index`.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a watch list for the architecture page:

- **Watched files:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- **Source files read for context:** the same set plus `tools/sync_rag.py`

Changes to any watched file trigger a wiki regeneration for the `architecture/02-rag-and-triage.md` page.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible LLM endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | Remote OtterWiki host for SSH doc fetch |

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` of `"CONTROL PLANE"` (master) or `"WORKER"`, aligning with the 3-tier asymmetric inference architecture where the control plane (Tier-0) handles routing and triage.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The lightweight routing/triage layer (3B model) that classifies prompts before they reach larger models. |
| **VRAM isolation** | Keeping the routing model in separate GPU memory so large reasoning models aren't displaced. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:59 PM EST.*
