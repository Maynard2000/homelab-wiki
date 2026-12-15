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
- **CHAT filter:** prompts ≤ 4 words with no known host/file targets (`ai-master`, `z170n`, `agx-orin`, `.py`, `.yml`, etc.) are classified CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and more.

**Layer 3 — Model fallback.** If no heuristic fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier word. If the model call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires **live cluster actions** or is purely conceptual. It returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | What kind of request |
| `matched_tools` | list of tool names | Tools from `REGISTRY` that can fulfill |
| `mutating` | `true` / `false` | Will this write/change state? |
| `missing_capability` | string or `null` | What's unavailable if ACTION_MISSING |

**Candidate matching** (`_top_candidates`) uses a lightweight TF-style scorer: it extracts stemmed words (first 5 chars for words ≥ 6 chars) from the prompt and context, scores each tool in `REGISTRY` by name/description overlap, and returns the top 8. Current-word stems score 2–3× higher than context-only stems.

**Special-case routing:** If the prompt contains incident-related keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) and `rag_search` is registered, the gate short-circuits to `ACTION_AVAILABLE` with `rag_search`, `read_file`, and `grep_repo` pre-matched. Similarly, `curate_wiki` triggers are detected for wiki-related requests.

**Mutation detection:** The gate flags `mutating: true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit. It also handles **confirmation flows** — detecting when the previous assistant message offered a tool creation (`"via create_tool if you confirm"`) or task execution (`"ready to execute this task. please confirm"`), and matching user confirmations like `yes`, `confirm`, `go ahead`, `proceed`, `stage it`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | Remote wiki host | SSH + Python script |

**Incremental updates** use a SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`). Only files whose content digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from the index.

**File filtering:** Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are excluded. All text passes through `redact_text()` before indexing.

The wiki collection runs an SSH command against `WIKI_HOST`, executing a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files and returns them as JSON.

### Wiki Planner Integration

`_wiki_planner.py` orchestrates wiki page generation. It defines page slugs with associated source files, RAG queries, and watch lists. The architecture page (`architecture/02-rag-and-triage.md`) watches all pipeline components: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`.

## 3. Deployment & Wiring

### Configuration

All endpoints are defined in `config.py`:

- **`ROUTER_URL`** — OpenAI-compatible endpoint for the 3B triage model (used by both `router_triage.py` and `capability_gate.py`).
- **`RAG_URL`** — Qdrant instance URL; `sync_rag.py` posts to `{RAG_URL}/index`.
- **`WIKI_HOST`** — Remote hostname/IP of the OtterWiki server for wiki doc collection.

### Tool Registry

`capability_gate.py` imports `REGISTRY` from `tools/`, which maps tool names to metadata (description, handler). The `sync_rag` tool registers itself with `TOOL_NAME = "sync_rag"` and `TOOL_DESC` describing its rebuild/update behavior.

### Data Flow

```
User Prompt
  → router_triage.class

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:25 PM EST.*
