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
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others.

Short prompts (≤ 4 words) that contain no known host or file targets are classified as CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier keywords. On failure, the function defaults to STRATEGY if strategy triggers match, otherwise CODE.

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
- **ACTION_AVAILABLE** — Request requires live data (cluster state, files, wiki, memory) and a matching tool exists.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Candidate matching** (`_top_candidates`) uses a lightweight TF-style scoring: prompt words are stemmed to 5 characters, matched against tool names (weight 3) and descriptions (weight 2), with context words scored at weight 1. The top 8 candidates are passed to the LLM for final classification.

**Special fast-paths** bypass the LLM for known patterns:

- Incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`.
- Tool creation flows (`create_tool`, `make a tool`) are detected via cue phrases and confirmation patterns from previous assistant messages.

**Mutating flag** is set `true` only when the user explicitly requests write, save, edit, restart, deploy, create, delete, or commit operations.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `wiki.home` remote | SSH + Python script |

**Incremental updates** use SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys.

**File filtering:**

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Explicitly excluded:** `inventory.json`, `static/sw.js`

All collected text passes through `redact_text()` before indexing to strip secrets. The wiki collection runs a remote Python one-liner over SSH on `WIKI_HOST`, reading from `/opt/otterwiki/app-data/repository`.

The RAG index endpoint is derived from `RAG_URL` (configured in `config.py`), and the node label is resolved from `inventory.json` for display purposes.

## 3. Deployment & Wiring

### File Watch Set

The `_wiki_planner.py` module defines the file watch list for the architecture/02-rag-and-triage wiki page:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

Changes to any of these files trigger a wiki regeneration cycle.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible LLM endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | Remote OtterWiki SSH target |

### Runtime Flow

1. User prompt arrives at `runner.py`.
2. `router_triage.classify_tier()` assigns CHAT/CODE/STRATEGY.
3. `capability_gate.evaluate_capability_gate()` determines intent and matched tools.
4. `history_budget.py` trims context to fit the target model's window.
5. If `ACTION_AVAILABLE`, the matched tools are invoked in a loop.
6. `rag_search` tool queries Qdrant for grounded documentation context.
7. Final response is assembled and returned.

The entire Tier-0 pipeline runs on the 3B model, keeping VRAM free for the larger reasoning models that handle the actual task execution downstream.

## Learning Corner: Acronyms (TLAs) & Key

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:36 PM EST.*
