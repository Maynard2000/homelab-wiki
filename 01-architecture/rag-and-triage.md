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
- **CHAT filter:** If the prompt is ≤ 4 words and contains no known hostnames or file extensions (`ai-master`, `z170n`, `agx-orin`, `pihole`, `.py`, `.yml`, etc.), it's classified CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and more.

**Layer 3 — Model fallback.** If heuristics don't resolve, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On timeout or failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a model tier, the capability gate determines **what the prompt actually needs**:

**Intent classification** (strict JSON output):

| Intent | Meaning |
|--------|---------|
| `REASONING` | Conceptual question, math, standalone coding — no live data needed |
| `ACTION_AVAILABLE` | Needs live cluster/repo/wiki data AND a matching tool exists |
| `ACTION_MISSING` | User commands an action no registered tool can perform |

**Candidate tool selection** (`_top_candidates`): A lightweight TF-style scorer matches prompt words (and prior context words) against the `REGISTRY` tool names and descriptions. Stop words are filtered, stems are truncated to 5 characters, and the top 8 candidates are passed to the 3B model for final intent classification.

**Mutation flag:** The gate sets `mutating: true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit — providing a safety boundary before destructive operations.

**Special-case shortcuts:** Hard-coded keyword checks bypass the model for common patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` via SSH | Remote `run_ssh` to `/opt/otterwiki/app-data/repository` |

**Incremental updates** use SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed since the last run are re-indexed. Stale entries (files deleted or renamed) are detected and removed. A `reset=True` flag forces a full rebuild.

**File filtering:** Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, and `.pending_tools` are skipped. All text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list alongside the core pipeline files, `history_budget.py` manages how much conversation history is included in each prompt to stay within the model's token limit. It sits between the capability gate and the runner, trimming older messages when the context would exceed budget.

## 3. Deployment & Wiring

### File Dependencies

The wiki planner (`_wiki_planner.py`) tracks these files for the architecture/02 page:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `tools/sync_rag.py`

Changes to any of these trigger a wiki regeneration for the Tier-0 architecture documentation.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki repo |

### Model Resolution

`capability_gate.py` dynamically resolves the router model at runtime by querying `{ROUTER_URL}/models`. It parses both OpenAI v1 (`models`) and legacy (`data`) response formats, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable. The resolved model name is cached in `_ROUTER_MODEL` for the process lifetime.

### Tool Registry Integration

The capability gate imports `REGISTRY` from `tools/__init__.py`. Each tool entry provides a `desc` field used for candidate scoring. The `rag_search` tool must be present in the registry for RAG-grounded answers to activate.

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags nodes with `role_badge` — `CONTROL PLANE` for the master node, `

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:39 AM EST.*
