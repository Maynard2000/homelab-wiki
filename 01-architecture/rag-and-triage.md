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

**Layer 2 — Keyword heuristics.** Three trigger lists are checked in order:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`, `design`, `strategy`.
- **CHAT filter:** Short prompts (≤ 4 words) with no known hostnames or file extensions default to CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `restart`, `service`, `gpu`, `inventory`, and others.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On failure, the function falls back to STRATEGY if strategy triggers are present, otherwise CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": false,
  "missing_capability": null
}
```

**Intent classification rules:**

- **REASONING** — Conceptual questions, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Requests to scan, audit, inspect, or read live state where a matching tool exists.
- **ACTION_MISSING** — External actions no tool can perform.

**Candidate selection** uses a lightweight TF-style scorer (`_top_candidates`): it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context words (weight 1), then returns the top 8 tools.

**Special-case overrides** fire before the LLM call:

- Incident keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`.
- Tool creation confirmation cues (`yes`, `confirm`, `go ahead`, `stage it`) are detected from previous assistant messages.

The `mutating` flag is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `wiki.home` remote | SSH + Python script |

**Incremental updates** use SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys.

**File filtering:**

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Excluded files:** `inventory.json`, `static/sw.js`

All collected text passes through `redact_text()` before indexing to strip secrets. The wiki collection runs an SSH command against `WIKI_HOST`, reading all `.md` files from `/opt/otterwiki/app-data/repository`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Config Key | Purpose |
|----------|-----------|---------|
| `ROUTER_URL` | `config.py` | 3B model inference |
| `RAG_URL` | `config.py` | Qdrant vector DB |
| `WIKI_HOST` | `config.py` | OtterWiki SSH target |

The router endpoint must expose OpenAI-compatible `/models` and `/chat/completions` routes. The capability gate queries `/models` at startup to discover the served model ID, falling back to `qwen2.5-3b-instruct` on failure.

### Wiki Planner Integration

The `_wiki_planner.py` module watches these files for changes and triggers wiki regeneration:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`
- `tools/` directory (for tool registry updates)

### Telemetry

The `telemetry_payload.py` module tags nodes with `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational context in monitoring output.

### Execution Flow Summary

1. User prompt arrives at `runner.py`.
2. `router_triage.py` assigns a tier (CHAT/CODE/STRATEGY).
3. `capability_gate.py` evaluates intent, matches tools, and flags mutations.
4. `history_budget.py` trims context to fit the target model's window.
5. The prompt is dispatched to the routed model with matched tools available.
6. If `rag_search` is invoked, Qdrant returns grounded chunks from the synced index.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:23 PM EST.*
