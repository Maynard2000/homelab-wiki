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

**Layer 2 — Keyword triggers.** A set of `strat_triggers` (e.g., `"architect"`, `"refactor"`, `"ansible"`, `"playbook"`, `"systemd"`) forces STRATEGY. A set of `tool_triggers` (e.g., `"hardware"`, `"status"`, `"deploy"`, `"git"`, `"rag"`, `"wiki"`) forces CODE.

**Layer 3 — Heuristic length check.** Short prompts (≤ 4 words) with no known target hostnames or file extensions default to CHAT.

**Layer 4 — LLM fallback.** If no rule fires, the prompt is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for the first matching tier keyword. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

- **`REASONING`** — Purely conceptual; no live cluster data needed.
- **`ACTION_AVAILABLE`** — A tool in the registry can fulfill the request.
- **`ACTION_MISSING`** — No tool can perform the requested action.
- **`mutating`** — `true` only when the user explicitly asks to write, deploy, restart, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 tools.

**Fast-path overrides** bypass the LLM for known patterns — e.g., incident-related keywords (`"oom"`, `"status=9"`, `"root cause"`) auto-match `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`"yes"`, `"confirm"`, `"proceed"`) are detected from `prev_assistant` to handle multi-turn tool staging.

The model name is resolved dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` via SSH | Remote `run_ssh` to `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. A **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`) enables incremental updates — only changed or new files are re-indexed. Deleted files are detected and removed from the index. All text passes through `redact_text()` before indexing to strip secrets.

The `RAG_URL` config value points to the Qdrant instance; `_rag_node_label()` resolves it to a human-readable `hostname (IP)` pair via `inventory.json`.

### _wiki_planner.py — Wiki Sync Watchers

The wiki planner defines file-watch mappings so that changes to core scripts (`capability_gate.py`, `router_triage.py`, `history_budget.py`, `runner.py`, `sync_rag.py`) trigger regeneration of the corresponding wiki pages. Each entry specifies a `slug`, `rag_query`, source `files`, and `watch` list.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Role |
|----------|----------|------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B triage + gate model |
| `RAG_URL` | HTTP (Qdrant API) | Vector search index |
| `WIKI_HOST` | SSH | OtterWiki repo access |

All three are defined in `config.py`. The router endpoint exposes `/models` and `/chat/completions`. The Qdrant instance exposes an `/index` endpoint for document upserts.

### File Layout

```
lab-runner/
├── config.py              # ROUTER_URL, RAG_URL, WIKI_HOST
├── router_triage.py       # Tier classification
├── capability_gate.py     # Intent + tool matching
├── history_budget.py      # Context window management
├── runner.py              # Prompt dispatch
├── web.py                 # Web interface
├── tools/
│   ├── __init__.py        # REGISTRY import
│   ├── sync_rag.py        # Qdrant index sync
│   └── _exec.py           # redact_text, run_ssh
```

### Wiki Sync Triggers

The `_wiki_planner.py` watcher list ensures documentation stays current. Key watched files for this subsystem:

- `capability_gate.py`, `router_triage.py`, `history_budget.py` → triggers `architecture/02-rag-and-triage.md`
- `tools/` directory → triggers `tools/03-tool-registry.md`
- `config.py`, `inventory.json` → triggers architecture overview page

### Telemetry

The `telemetry_payload.py` module tags each node with a `role_badge` — `"CONTROL PLANE"` for the master node, `"WORKER"` otherwise — providing operational context for monitoring dashboards.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:41 PM EST.*
