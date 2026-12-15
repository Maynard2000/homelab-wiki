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

**Layer 3 — Model fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns a single word: CHAT, CODE, or STRATEGY. If the call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects the model tier, the capability gate determines **what the prompt actually needs**:

**Intent classification** produces strict JSON with three possible intents:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Conceptual, math, or standalone coding — no live data needed |
| `ACTION_AVAILABLE` | Needs live cluster/repo/wiki data AND a matching tool exists |
| `ACTION_MISSING` | User commands an action no tool can perform |

The gate also sets a `mutating` boolean — `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate tool selection** uses a lightweight scoring function (`_top_candidates`) that:

1. Tokenizes the prompt and prior context, stripping stop words.
2. Stems words to 5 characters for fuzzy matching.
3. Scores each tool in `REGISTRY` by name-match weight (3×) and description-match weight (2×), plus context-only matches (1×).
4. Returns the top 8 candidates with descriptions truncated to 110 chars.

**Special-case shortcuts** bypass the model call entirely:

- Prompts containing `lesson`, `oom`, `status=9`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`.
- Confirmation cues (`yes`, `confirm`, `go ahead`, `do it`, `proceed`) are detected when the previous assistant message offered a `create_tool` or mutating action.

**Model discovery** (`_get_router_model`) queries `ROUTER_URL/models` with a 2-second timeout, falling back to `qwen2.5-3b-instruct` if unreachable.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys.

**Filtering rules:**

- Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`.
- Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- Explicitly excluded files: `inventory.json`, `static/sw.js`.
- All text passes through `redact_text()` before indexing.

The index endpoint is `RAG_URL/index`. The `reset` flag forces a full rebuild.

### history_budget.py & runner.py

`history_budget.py` manages the conversation context window, trimming older messages to stay within token limits. `runner.py` is the final dispatcher — it receives the tier, intent, and matched tools, then routes the prompt to the appropriate model endpoint or executes tool calls in a loop.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **file-watch manifest** for the architecture page. It monitors these files for changes:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

When any watched file changes, the wiki planner triggers a regeneration of the `architecture/02-rag-and-triage.md` page, pulling in the latest source code and RAG context.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible LLM endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki repo |

### Telemetry

The `telemetry_payload.py` module tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — which feeds into the routing and capability decisions.

### Data Flow Summary

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:14 AM EST.*
