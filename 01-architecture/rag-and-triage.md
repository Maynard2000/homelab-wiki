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

Short prompts (≤ 4 words) that contain no known hostnames or file extensions default to CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier keywords. If the LLM call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and classifies intent into one of three states:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Conceptual question; no live data needed |
| `ACTION_AVAILABLE` | Live cluster/file/wiki lookup needed; tool exists |
| `ACTION_MISSING` | External action requested; no tool available |

The gate also sets a **`mutating`** boolean — `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring algorithm: it extracts stemmed words from the prompt and prior context, scores each tool's name and description against those stems, and returns the top 8 matches. This avoids expensive embeddings at the gate stage.

**Special-case shortcuts** are hardcoded for common patterns:

- Prompts mentioning `lesson`, `oom`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`.
- Prompts matching `create_tool` confirmation cues (`yes`, `confirm`, `go ahead`, `proceed`) are handled inline.

The gate sends its classification prompt to the same `ROUTER_URL` model, requesting strict JSON output.

### sync_rag.py — Vector Index Builder

The [RAG](/glossary#rag) sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` via SSH | Remote `run_ssh` to `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. All text passes through `redact_text()` before indexing to strip secrets.

**Incremental updates** are tracked via a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run, only files whose digest changed are re-indexed; stale entries (deleted files) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

The Qdrant endpoint is configured via `RAG_URL` in `config.py`, and the index endpoint is `{RAG_URL}/index`.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a watch list for the architecture page:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

Changes to any of these files trigger a wiki regeneration for the `architecture/02-rag-and-triage.md` slug, pulling in the latest source code and RAG context.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible LLM endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki repo |

### Data Flow Summary

1. User prompt arrives at `runner.py`.
2. `router_triage.py` classifies tier → selects model size.
3. `capability_gate.py` evaluates intent → selects tools.
4. `history_budget.py` trims context to fit token limits.
5. `runner.py` dispatches to the chosen model with matched tools.
6. If `rag_search` is invoked, results come from the Qdrant index kept fresh by `sync_rag.py`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The lightweight routing/triage layer that runs before any heavy model is invoked. |
| **VRAM** | Video RAM — GPU memory. VRAM isolation means keeping small models on GPU while larger ones load only when needed. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **Qdrant** | An

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:14 AM EST.*
