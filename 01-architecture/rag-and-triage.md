# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the **Tier-0 intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **VRAM isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

The pipeline flows through four sequential components:

1. **`router_triage.py`** — Classifies prompts into three tiers: **CHAT**, **CODE**, or **STRATEGY**.
2. **`capability_gate.py`** — Determines intent (`REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING`), matches candidate tools from the registry, and flags mutating operations.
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

This script classifies prompts using a **multi-layer decision cascade**:

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A curated list of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Tool-oriented keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

**Layer 4 — Default.** If the LLM call fails or returns an unparseable response, the script falls back to a final keyword check; anything unmatched defaults to **CODE**.

### capability_gate.py — Intent & Tool Matching

Once triage selects a tier, the capability gate determines *what kind of action* is needed:

- **`REASONING`** — Purely conceptual questions, math, or standalone coding help needing no live cluster data.
- **`ACTION_AVAILABLE`** — The request involves live data (scan, audit, check, inspect, wiki, memory, history) *and* a matching tool exists in the `REGISTRY`.
- **`ACTION_MISSING`** — The user commands an external action no registered tool can perform.

The gate also sets a **`mutating`** boolean — `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit. This flag is critical for safety gating.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring function: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and from prior context (weight 1), then returns the top 8 tools from `REGISTRY`. This avoids expensive embedding lookups at gate time.

**Special-case shortcuts** are hardcoded for common patterns: incident-related keywords (`lesson`, `oom`, `root cause`) auto-route to `rag_search`, `read_file`, and `grep_repo`; wiki-curation keywords trigger `curate_wiki`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected from `prev_assistant` to handle multi-turn tool-approval flows.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is SHA-256 hashed (first 16 hex chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries are deleted. All text passes through `redact_text()` before indexing to strip secrets.

The wiki collection step SSHes into `WIKI_HOST`, runs a Python one-liner to collect all `.md` files from `/opt/otterwiki/app-data/repository`, and returns them as JSON. The resolved node label is looked up from `inventory.json` for human-readable logging.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the triage tier, gate intent, and matched tools, then routes the prompt to the appropriate model endpoint or executes tool calls in a loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | Triage + gate inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + index |
| `WIKI_HOST` | SSH | Remote wiki doc collection |

`ROUTER_URL` must expose `/models` and `/chat/completions`. The gate queries `/models` at startup to auto-detect the served model name, falling back to `qwen2.5-3b-instruct` if unreachable.

### Wiki Planner Integration

The `_wiki_planner.py` module watches these files for change-triggered wiki regeneration: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. When any watched file changes, the planner queues a wiki page update with the relevant RAG query and source files.

### Telemetry

`telemetry_payload.py` tags the node role as `CONTROL PLANE` (master) or `WORKER` based on the `is_master` flag, ensuring the pipeline's operational context is logged with each request.

### Key Config Values

All URLs and paths are centralized in `config.py`:

- **`ROUTER_URL`** — Base URL for the 3B inference server.
- **`RAG_URL`** — Base URL for the Qdrant instance.
- **`WIKI_HOST`** — Hostname/IP of the OtterWiki server for SSH-based doc collection.

##

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:00 PM EST.*
