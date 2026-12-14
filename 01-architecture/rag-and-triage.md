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

Short prompts (≤ 4 words) that contain no known host or file targets are classified CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier keywords. On failure, the function falls back to STRATEGY if strategy triggers are present, otherwise CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines **what the prompt actually needs**:

- **`_get_router_model()`** — Queries `ROUTER_URL/models` to discover the active model ID, defaulting to `qwen2.5-3b-instruct`.
- **`_top_candidates(prompt, context, k=8)`** — Scores every tool in `REGISTRY` against the prompt using stemmed keyword matching. Current-prompt stems score 3× in tool names and 2× in descriptions; context-only stems score 1×. The top 8 candidates are returned.
- **`evaluate_capability_gate()`** — The main entry point. It returns a structured dict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No tools needed |
| | `ACTION_AVAILABLE` | Tool match found |
| | `ACTION_MISSING` | No tool can help |
| `matched_tools` | list of names | Candidate tools |
| `mutating` | bool | Write/deploy/delete? |
| `missing_capability` | string or null | Gap description |

The gate includes **hard-coded fast paths** for common patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`. It also detects tool-creation workflows (`create_tool` cues) and confirmation flows (`"yes"`, `"confirm"`, `"go ahead"`).

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is **redacted** via `redact_text()` before indexing.

Incremental updates use a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`). Only files whose digest changed since the last run are re-indexed. Stale entries (files deleted or renamed) are detected and removed. A `reset=True` flag forces a full rebuild.

The target endpoint is `RAG_URL/index`, configured in `config.py`.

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
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible LLM endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki docs |

### Tool Registry Integration

`capability_gate.py` imports `REGISTRY` from `tools/`, which is the central tool manifest. Each tool entry provides a `name` and `desc` used by `_top_candidates()` for keyword scoring. The `rag_search` tool must be present in the registry for the RAG fast-path to activate.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + matched_tools)
  → history_budget.py (context trimming)
  → runner.py (dispatch to model or tool)
```

The RAG pipeline runs independently:

```
sync_rag.py → collect docs → hash diff → Qdrant /index
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The lightweight routing layer that runs before any heavy model is invoked. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:59 AM EST.*
