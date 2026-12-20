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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all heuristics:

- `@router` or `@3b` → **CHAT**
- `@14b` or `@tactician` → **CODE**
- `@32b`, `@35b`, `@strategist`, `@think` → **STRATEGY**

**Layer 2 — Length heuristic.** Prompts ≥ 601 characters auto-escalate to **STRATEGY**.

**Layer 3 — Keyword triggers.** Two trigger sets are checked:

- *Strategy triggers*: `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`.
- *Tool triggers*: `hardware`, `ram`, `status`, `health`, `scan`, `check`, `deploy`, `git`, `gpu`, `wiki`, `rag`, `log`, `restart`, and more.

**Layer 4 — Short-prompt guard.** If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as **CHAT**.

**Layer 5 — LLM fallback.** If all heuristics miss, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword.

**Final fallback.** If the LLM call fails, strategy triggers are re-checked; otherwise the default is **CODE**.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name", ...],
  "mutating": true/false,
  "missing_capability": "short phrase or null"
}
```

**Intent rules:**

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Request to scan, audit, check, inspect, read, or list live state AND a matching tool exists in the registry.
- **ACTION_MISSING** — User commands an external action no tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate matching** (`_top_candidates`) uses a stem-based scoring algorithm:

1. Extracts words ≥ 3 chars from the prompt, removing stop words.
2. Stems words ≥ 6 chars to their first 5 characters.
3. Scores each registry tool by matching stems against tool name (weight 3) and description (weight 2).
4. Returns the top 8 candidates sorted by score.

**Special-case shortcuts** bypass the LLM for known patterns:

- Incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`.
- Tool creation flows (`create_tool`, `make a tool`) are detected via `create_cues` and confirmation phrases.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys.

**Filtering rules:**

- Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`
- Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- All text is passed through `redact_text()` before indexing to strip secrets.

### _wiki_planner.py — Watch & Regeneration

The wiki planner maps wiki slugs to source files and watch lists. For the Tier-0 architecture page (`architecture/02-rag-and-triage.md`), it watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

When any watched file changes, the planner triggers regeneration of the corresponding wiki page with fresh RAG context.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | Triage + gate inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + index |
| `WIKI_HOST` | SSH | OtterWiki doc retrieval |

`ROUTER_URL` exposes `/models` (model discovery) and `/chat/completions` (inference). The gate auto-discovers the model ID from `/models`, falling back to `qwen2.5-3b-instruct`.

### Configuration

All URLs and host references are centralized in `config.py`:

- `ROUTER_URL` — base URL for the 3B inference server
- `RAG_URL` — base URL for the Qdrant instance
- `WIKI_HOST` — hostname/IP of the OtterWiki server

### Tool Registry Integration

The `REGISTRY` dict (imported from `tools/`) maps tool names to metadata including `desc` (description). The capability gate iterates this registry during candidate matching. Tools must be registered here to be discoverable.

### Execution Flow

```
User prompt
  → router_triage.classify_tier()     # CHAT

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:32 PM EST.*
