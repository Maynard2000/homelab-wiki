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
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, and others.

Short prompts (≤ 4 words) that contain no known cluster targets (`ai-master`, `z170n`, `agx-orin`, `pihole`, `sandbox`, etc.) default to CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. If the LLM call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The capability gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No live data needed |
| | `ACTION_AVAILABLE` | Tool exists for request |
| | `ACTION_MISSING` | No tool can fulfill |
| `mutating` | `true`/`false` | Write/deploy/delete flagged |
| `matched_tools` | list | Candidate tool names |
| `missing_capability` | string/null | What's unavailable |

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring algorithm: it extracts stemmed words from the prompt (weight 3 for name matches, 2 for description matches) and prior context (weight 1), then returns the top 8 tools by score. Stop words are filtered out.

**Special-case routing** is hardcoded for common patterns:

- Incident/OOM/lesson queries → `rag_search`, `read_file`, `grep_repo`.
- Wiki curation requests → `curate_wiki`.
- Tool creation confirmations (`"yes"`, `"confirm"`, `"stage it"`) → `create_tool`.

The gate also queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct` if unreachable.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

**Incremental updates** are achieved via SHA-256 hash caching in `~/.cache/raphael_rag_hashes.json`. Only files whose content digest has changed are re-indexed. Stale entries (files deleted since last sync) are detected and removed. A `reset=True` flag forces a full rebuild.

**Filtering rules:**

- Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`.
- Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- Excluded files: `inventory.json`, `static/sw.js`.
- All text is passed through `redact_text()` to strip secrets before indexing.

The sync endpoint is `RAG_URL/index`, and the node label is resolved from `inventory.json` for display purposes.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **file-watch manifest** that triggers wiki regeneration when core pipeline files change. The watched files for the architecture page are:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

When any of these files are modified, the planner issues a RAG query (`"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`) and pulls relevant source files to regenerate the wiki page automatically.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible LLM endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki repo |

### Telemetry

The `telemetry_payload.py` module tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational context that feeds into the triage and capability decisions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The lightweight, always-on intelligence layer that routes requests before they reach larger models. |
| **VRAM** | Video Random-Access Memory — GPU memory. VRAM isolation means keeping small models resident so large models

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:40 AM EST.*
