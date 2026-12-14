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

**Layer 2 — Keyword heuristics.** Two trigger lists fire before any [LLM](/glossary#llm) call:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **CHAT filter:** If the prompt is ≤ 4 words *and* contains no known hostnames or file extensions, it's CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, `list`, and more.

**Layer 3 — LLM fallback.** If no heuristic fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier word. If the LLM call fails or times out (2.5 s), the function falls back to STRATEGY if strategy triggers are present, otherwise defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires **live cluster actions** or is purely **reasoning**. It returns a structured JSON dict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | Does the prompt need tools? |
| `matched_tools` | list of tool names | Which REGISTRY tools apply |
| `mutating` | `true` / `false` | Will state be changed? |
| `missing_capability` | string or `null` | What's unavailable? |

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scorer: it extracts stemmed keywords from the prompt and context, scores each tool in `REGISTRY` by name/description overlap, and returns the top 8. Stop words are filtered out.

**Special-case routing:** If the prompt contains incident-related keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) and `rag_search` is registered, the gate short-circuits to `ACTION_AVAILABLE` with `rag_search`, `read_file`, and `grep_repo` pre-matched — bypassing the LLM call entirely.

The gate also detects **create-tool workflows**: if the previous assistant message offered `create_tool` and the user confirms (`yes`, `confirm`, `go ahead`, `do it`, `proceed`, `stage it`), the gate routes accordingly without re-classification.

### sync_rag.py — Vector Index Pipeline

The [RAG](/glossary#rag) sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` remote | SSH + Python script |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Stale keys (files deleted since last sync) are detected and removed from the index. A `reset=True` flag forces a full rebuild.

**File filtering:** Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are excluded. All text passes through `redact_text()` before indexing.

The wiki collection runs an SSH command against `WIKI_HOST`, executing a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files and returns JSON. Results are redacted and tagged with source `"otterwiki"`.

### Wiki Planner Integration

The `_wiki_planner.py` module tracks which files to watch for each wiki page, enabling automated regeneration. The architecture page (`architecture/02-rag-and-triage.md`) watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`.

## 3. Deployment & Wiring

### Configuration Dependencies

All components import from `config.py`:

- **`ROUTER_URL`** — OpenAI-compatible endpoint for the 3B triage model (used by both `router_triage.py` and `capability_gate.py`).
- **`RAG_URL`** — Qdrant server endpoint (used by `sync_rag.py` for index operations).
- **`WIKI_HOST`** — Remote hostname/IP of the OtterWiki instance (used by `sync_rag.py` for SSH-based wiki scraping).

### Tool Registry

`capability_gate.py` imports `REGISTRY` from `tools/`, which maps tool names to metadata dicts containing `desc` fields used for candidate scoring. Tools like `rag_search`, `read_file`, `grep_repo`, and `curate_wiki` are registered here.

### Execution Flow

```
User Prompt
  → router_triage.classify_tier()     # CHAT / CODE / STRATEGY
  → capability_gate.evaluate_capability_gate()  # intent + tools
  → history_budget (context trimming)
  → runner.py dispatches to model or tool loop
```

The RAG pipeline runs independently via `sync

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:26 PM EST.*
