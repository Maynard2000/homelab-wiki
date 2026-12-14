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

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, `list`, and others.

Short prompts (≤ 4 words) that contain no known host or file-extension targets default to CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier keywords. On failure, the function falls back to a keyword-only STRATEGY-vs-CODE decision.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "description or null"
}
```

**Intent definitions:**

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Request requires live data (cluster state, inventory, files, wiki, memory) and a matching tool exists.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Candidate matching** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed words from the prompt (weight 3 for name matches, 2 for description matches) and from prior context (weight 1), then returns the top 8 tools.

**Special fast-paths** include:

- Incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) → auto-match `rag_search`, `read_file`, `grep_repo`.
- Tool creation flows (`create_tool`, `make a tool`) with confirmation-cue detection for staged approvals.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `wiki.home` remote | SSH + Python script |

**Incremental indexing** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or new/deleted files) are re-indexed. A `reset=True` flag forces a full rebuild.

**File filtering:** Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are excluded. All text passes through `redact_text()` before indexing.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list alongside the gate components, `history_budget.py` manages conversation history length to ensure prompts stay within the target model's token limit. It is a core dependency of `runner.py`.

## 3. Deployment & Wiring

### File Locations & Watch Paths

The `_wiki_planner.py` module defines the canonical file set for the Tier-0 architecture page:

| File | Role |
|------|------|
| `capability_gate.py` | Intent classification |
| `router_triage.py` | Tier routing |
| `history_budget.py` | Context budgeting |
| `web.py` | Web interface |
| `runner.py` | Prompt dispatch |
| `tools/sync_rag.py` | RAG index sync |

All files reside under `RUNNER_DIR` (typically `~/lab-runner/`). The planner watches these files for changes and triggers wiki regeneration when any are modified.

### Configuration Dependencies

- **`ROUTER_URL`** — imported from `config.py`; points to the OpenAI-compatible endpoint serving `qwen2.5-3b-instruct`.
- **`RAG_URL`** — imported from `config.py`; points to the Qdrant instance.
- **`WIKI_HOST`** — imported from `config.py`; hostname/IP of the OtterWiki server for remote doc collection.
- **`inventory.json`** — used by `_rag_node_label()` to resolve the RAG host's human-readable name.

### RAG Index Endpoint

The sync tool posts to `{RAG_URL}/index` for document upsertion. The Qdrant node label is resolved by matching `RAG_URL`'s hostname against entries in `inventory.json`.

### Tool Registry Integration

`capability_gate.py` imports `REGISTRY` from the `tools` package. Each tool entry provides a `name` and `desc` used for candidate matching. The `rag_search` tool must be present in the registry for incident-related fast-paths to activate.

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:23 AM EST.*
