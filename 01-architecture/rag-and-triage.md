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

Prompts ≥ 601 characters auto-escalate to STRATEGY.

**Layer 2 — Keyword heuristics.** Two trigger lists fire before any model call:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others.

Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — Model fallback.** If heuristics are inconclusive, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier word. If the model call fails, a final keyword re-check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires **live cluster data** or is purely conceptual. It returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No tools needed |
| `intent` | `ACTION_AVAILABLE` | Tool match found |
| `intent` | `ACTION_MISSING` | No tool can help |
| `mutating` | `bool` | Write/deploy/delete flagged |

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scorer against the `REGISTRY` dictionary. It extracts stemmed words (first 5 chars for words ≥ 6 chars), scores each tool by name-match weight (3×) and description-match weight (2×), and returns the top 8 candidates. Context words from previous turns receive a lower weight (1×).

**Special-case shortcuts** bypass the model call entirely:

- Prompts containing `lesson`, `oom`, `status=9`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`.
- Confirmation cues (`yes`, `confirm`, `go ahead`, `do it`, `proceed`) are detected against the previous assistant message to handle multi-turn tool execution flows.
- Tool creation requests (`make a tool`, `create a tool`, `scaffold a tool`) are detected via cue phrases.

The model name is resolved dynamically from `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | Remote via SSH | `run_ssh` to `WIKI_HOST` |

**Incremental sync** uses SHA-256 hashes (first 16 chars) cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Stale keys (files deleted since last sync) are detected and removed from the index.

**File filtering:**

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`.
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- **Excluded files:** `inventory.json`, `static/sw.js`.

All collected text passes through `redact_text()` before indexing to strip secrets. The wiki collection runs a remote Python one-liner over SSH to gather all `.md` files from `/opt/otterwiki/app-data/repository`, skipping dotfiles.

### history_budget.py & runner.py

`history_budget.py` manages the conversation context window, trimming older messages to stay within the model's token limit. `runner.py` is the final dispatcher — it receives the triage tier, capability gate verdict, and budgeted context, then routes to the appropriate model endpoint or executes matched tools in a loop.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines file-watch groups that trigger wiki regeneration. The Tier-0 architecture page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

These are the core pipeline files. Changes to any of them flag the wiki page for re-planning.

### Key Configuration Values

| Config Key | Source | Purpose |
|------------|--------|---------|
| `ROUTER_URL` | `config.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `config.py` | Qdrant server base URL |
| `WIKI_HOST` | `config.py` | SSH target for OtterWiki repo |

### RAG Index Endpoint

The sync tool posts to `{RAG_URL}/index`. The node label is resolved by matching `RAG_URL`'s hostname against `inventory.json` entries, producing a human-readable `hostname (IP)` label for telemetry.

### Telemetry

The `telemetry_payload.py` module tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — providing operational context in monitoring output.

## Learning Corner: Acronyms (TLAs) & Key Concepts

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:07 AM EST.*
