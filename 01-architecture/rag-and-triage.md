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

Prompts ≥ 601 characters are also forced to STRATEGY.

**Layer 2 — Keyword heuristics.** Trigger lists map to tiers without any model call:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **CHAT heuristic:** ≤ 4 words with no known host/file targets → CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, `show`, `list`, and more.

**Layer 3 — Model fallback.** If neither layer resolves, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On timeout (2.5 s) or error, a final keyword fallback defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires **live cluster actions** or is purely **reasoning**. It returns a structured JSON object:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | What kind of request |
| `matched_tools` | list of tool names | Tools from `REGISTRY` that can handle it |
| `mutating` | `true` / `false` | Will it write/change state? |
| `missing_capability` | string or `null` | What's unavailable if ACTION_MISSING |

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scorer: it extracts stemmed words (first 5 chars for words ≥ 6) from the prompt and prior context, scores each tool in `REGISTRY` by name-match weight (3) and description-match weight (2), then returns the top 8.

**Special-case shortcuts** bypass the model call entirely:

- If `rag_search` is registered and the prompt mentions `lesson`, `oom`, `incident`, or `root cause` → immediately returns `ACTION_AVAILABLE` with `rag_search`, `read_file`, `grep_repo`.
- If `curate_wiki` is registered and wiki-related keywords appear → similar shortcut.
- Tool creation flows (`create_tool`, `make a tool`) and confirmation cues (`yes`, `confirm`, `go ahead`) are detected from `prev_assistant` text to handle multi-turn tool staging.

The model call itself uses `GATE_PROMPT` — a strict JSON-output system prompt sent to the same `qwen2.5-3b-instruct` instance. The router model name is discovered dynamically via `ROUTER_URL/models` and cached in `_ROUTER_MODEL`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local `rglob` scan |
| `lab-runner` | `~/lab-runner` | Local `rglob` scan |
| `otterwiki` | `WIKI_HOST` remote | SSH + Python one-liner |

**Incremental hashing:** Each document's SHA-256 digest (first 16 hex chars) is cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed. Stale keys (files deleted since last sync) are detected and removed from Qdrant.

**Filtering rules:**

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`.
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- **Excluded files:** `inventory.json`, `static/sw.js`.
- All text is passed through `redact_text()` before indexing to strip secrets.

The wiki collection runs over SSH to `WIKI_HOST`, executing a Python snippet that walks `/opt/otterwiki/app-data/repository` for `.md` files and returns JSON. Results are redacted and tagged with source `"otterwiki"`.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for the architecture page:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

When any watched file changes, the wiki planner triggers a regeneration of the `architecture/02-rag-and-triage.md` page, pulling in the relevant source files and a RAG query (`"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`).

### Key Configuration Values

| Config Key | Source | Role |
|------------|--------|------|
| `ROUTER_URL` | `config.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `config.py` | Qdrant server base URL |
| `WIKI_HOST` | `config.py` | Remote host for OtterWiki SSH access |

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (context trimming)
  → runner.py (dispatch to model or tool)

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:46 AM EST.*
