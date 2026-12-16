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

**Layer 2 — Keyword heuristics.** If no tag is present, the script checks for trigger words:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **CHAT heuristic:** Prompts ≤ 4 words with no known host/file targets are classified CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, `list`, and more.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. If the LLM call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines **what the prompt actually needs**:

- **`_get_router_model()`** — Queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct`.
- **`_top_candidates(prompt, context, k=8)`** — Scores every tool in `REGISTRY` against the prompt using stem-matching (5-char prefixes). Current-prompt matches score 2–3× higher than context-only matches. Returns the top 8 candidates.
- **`evaluate_capability_gate(prompt, ...)`** — Classifies into one of three intents:

| Intent | Meaning |
|--------|---------|
| `REASONING` | No live data needed; pure concept/math/code help |
| `ACTION_AVAILABLE` | Needs cluster/file/wiki data; tool exists |
| `ACTION_MISSING` | User wants something no tool can do |

The gate also sets a **`mutating`** flag (`true` only for write/edit/restart/deploy/create/delete/commit) and detects tool-creation workflows via cue phrases like `"make a tool"` or `"create a tool"`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path |
|--------|------|
| `homelab-iac` | `~/homelab-iac` |
| `lab-runner` | `~/lab-runner` |
| OtterWiki | `/opt/otterwiki/app-data/repository` (via SSH) |

Key behaviors:
- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py` only.
- **Skip directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- **Incremental hashing:** SHA-256 digests (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed.
- **Stale deletion:** Files removed from repos are detected and deleted from the index.
- **Redaction:** All text passes through `redact_text()` before indexing to strip secrets.
- **Wiki collection:** Uses `run_ssh()` to execute a Python one-liner on `WIKI_HOST`, collecting all `.md` files as JSON.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher that selects the model endpoint and executes the prompt, potentially looping through tool calls.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for the architecture page:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

When any watched file changes, the wiki planner triggers a regeneration of the `architecture/02-rag-and-triage.md` page, ensuring documentation stays in sync with code.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant index endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki |

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` — `"CONTROL PLANE"` for the master node, `"WORKER"` otherwise — providing operational visibility into which tier-0 components run where.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool candidates)
  → history_budget.py (context trimming)
  → runner.py (model dispatch + tool loop)
  → Response
```

The RAG pipeline runs independently:

```
Repos + Wiki → sync_rag.py → Qdrant vector index
                                ↑
                    rag_search tool queries
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The lightweight routing/triage layer that runs before any heavy model, using a small 3B parameter model to minimize VRAM usage. |
| **VRAM** | Video Random-Access Memory — GPU memory

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:06 AM EST.*
