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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all other logic:

- `@router` or `@3b` → **CHAT**
- `@14b` or `@tactician` → **CODE**
- `@32b`, `@35b`, `@strategist`, or `@think` → **STRATEGY**

**Layer 2 — Length heuristic.** Prompts ≥ 601 characters are automatically escalated to **STRATEGY**.

**Layer 3 — Keyword triggers.** Two trigger sets are checked in order:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others → **CODE**.

Short prompts (≤ 4 words) with no known target keywords default to **CHAT**.

**Layer 4 — LLM fallback.** If no heuristic fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On failure, a final keyword check defaults to **STRATEGY** or **CODE**.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`tools.REGISTRY`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "short phrase or null"
}
```

**Intent classification rules:**

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — Any request to scan, audit, check, verify, inspect, read, or list live state where a matching tool exists in the registry.
- **ACTION_MISSING** — User commands an external action or hardware control that no registered tool can perform. Conversational statements are never classified as ACTION_MISSING.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring approach: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context words (weight 1), then returns the top 8 matches. This avoids embedding overhead at the gate level.

**Special-case shortcuts** are hardcoded for common patterns:

- Prompts mentioning `lesson`, `oom`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`.
- Tool creation flows (`create_tool`) are detected via cue phrases like "make a tool", "build a tool", "scaffold a tool".
- Confirmation detection checks previous assistant messages for phrases like "via create_tool if you confirm" or "ready to execute this task".

The router model name is resolved dynamically from `ROUTER_URL/models` at first call, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose content hash has changed are re-indexed. Deleted files (present in cache but absent from disk) are removed from the index. A `reset=True` flag forces a full rebuild.

**File filtering:**

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Explicitly excluded files:** `inventory.json`, `static/sw.js`

All collected text passes through `redact_text()` before indexing, ensuring secrets are stripped.

### history_budget.py & runner.py

`history_budget.py` manages the conversation context window, trimming older messages to stay within the model's token limit. `runner.py` is the final dispatch point — it receives the triage tier, gate verdict, and budgeted context, then routes the request to the appropriate model endpoint or executes matched tools.

## 3. Deployment & Wiring

### Watched Files

The `_wiki_planner.py` module tracks these files for automatic wiki regeneration:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

Changes to any of these trigger a rebuild of the corresponding architecture documentation page (`architecture/02-rag-and-triage.md`).

### Key Configuration Values

| Setting | Source | Role |
|---------|--------|------|
| `ROUTER_URL` | `config.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `config.py` | Qdrant server base URL |
| `WIKI_HOST` | `config.py` | SSH target for OtterWiki repo |

### Ports & Endpoints

- **`ROUTER_URL`** — Exposes `/chat/completions` and `/models` (OpenAI-compatible). Used by both triage and capability gate.
- **`

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:01 AM EST.*
