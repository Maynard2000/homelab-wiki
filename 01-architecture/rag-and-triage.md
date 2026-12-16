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
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `node`, `gpu`, and others.

Short prompts (≤ 4 words) that contain no known hostnames or file extensions default to CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On failure, the function falls back to STRATEGY if strategy triggers are present, otherwise CODE.

### capability_gate.py — Intent & Tool Matching

The capability gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/__init__.py`) and produces a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "short phrase or null"
}
```

**Intent classification rules:**

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Request requires live data (scan, audit, check, inspect) AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an external action no tool can perform.

**Candidate matching** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed words (5-char prefix) from the prompt and context, scores each tool's name and description against those stems, and returns the top 8 matches. Name matches score 3×, description matches score 2×.

**Mutation detection** flags `mutating: true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Special-case shortcuts** exist for common patterns: incident/root-cause queries auto-match `rag_search`, `read_file`, and `grep_repo`; wiki curation queries auto-match `curate_wiki`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys.

**Filtering rules:**
- Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`
- Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- Skipped files: `inventory.json`, `static/sw.js`
- All text is passed through `redact_text()` before indexing to strip secrets.

The index endpoint is `RAG_URL/index`. The `_rag_node_label()` helper resolves the RAG host to a human-readable `hostname (IP)` label using `inventory.json`.

### history_budget.py & runner.py

`history_budget.py` manages the conversation context window to stay within model token limits. `runner.py` is the final dispatch point — it receives the tier classification and capability gate verdict, then routes the prompt to the appropriate model endpoint or executes matched tools.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines file-watch groups that trigger wiki regeneration. The Tier-0 architecture page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files flag the wiki page for re-planning.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki repo |

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — which informs routing decisions about where tools execute.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The lightweight routing/triage layer that runs before any heavy model inference. |
| **VRAM isolation** | Keeping small models (3B) on dedicated GPU memory so larger models (14B, 32B+) aren't displaced. |
| **RAG**

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:52 AM EST.*
