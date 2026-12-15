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
- **CHAT heuristic:** prompts ≤ 4 words with no known hostnames or file extensions.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `node`, `gpu`, `list`, and others.

**Layer 3 — Model fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a model tier, the capability gate determines **what the prompt actually needs**:

- **`_get_router_model()`** — Queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct`.
- **`_top_candidates(prompt, context, k=8)`** — Scores every tool in `REGISTRY` against the prompt using stemmed keyword matching. Current-prompt stems score 3× (name match) or 2× (description match); context-only stems score 1×. Returns the top 8 candidates with truncated descriptions.
- **`evaluate_capability_gate()`** — The main entry point. Returns a JSON dict with:

| Field | Values |
|-------|--------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` |
| `matched_tools` | List of tool names |
| `mutating` | `true` if write/edit/deploy/delete |
| `missing_capability` | Phrase or `null` |

The gate also handles **tool creation flows** — detecting cues like `"make a tool"` or `"create a tool"` and confirmation phrases like `"yes"`, `"confirm"`, `"go ahead"` — to orchestrate the `create_tool` workflow.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` via SSH | Remote `run_ssh` to `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or new/deleted files) are re-indexed. A `reset=True` flag forces a full rebuild.

**Filtering rules:**
- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Excluded files:** `inventory.json`, `static/sw.js`
- All text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list alongside the core pipeline files, `history_budget.py` manages conversation history to stay within the model's token limit, ensuring the context window doesn't overflow when routing to larger models.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` orchestrator tracks these files for the architecture/02 page:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

Changes to any of these trigger a wiki regeneration for the `architecture/02-rag-and-triage.md` slug.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant index endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki |

### Telemetry

The `telemetry_payload.py` module tags nodes with `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — providing operational visibility into which tier each node serves.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool candidates)
  → history_budget.py (trim context)
  → runner.py (dispatch to model or tool)
  → [optional] rag_search → Qdrant (synced by sync_rag.py)
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The lightweight routing/triage layer that runs before any heavy model is invoked. |
| **VRAM** | Video Random-Access Memory — GPU memory. VRAM isolation means keeping small models on GPU

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:51 PM EST.*
