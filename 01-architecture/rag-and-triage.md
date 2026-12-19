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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all heuristics: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A set of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) route to CODE.

**Layer 3 — LLM fallback.** If no heuristic fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or times out (2.5 s), a final keyword check applies; the fallback default is CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or external actions. It uses a **structured JSON prompt** sent to the same 3B router model, asking for four fields:

- **`intent`** — `REASONING` (purely conceptual, no live data needed), `ACTION_AVAILABLE` (requires tools that exist in the registry), or `ACTION_MISSING` (requires capabilities no tool provides).
- **`matched_tools`** — List of tool names from `REGISTRY` that can fulfill the request.
- **`mutating`** — `true` only if the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.
- **`missing_capability`** — Short phrase describing what's unavailable, or `null`.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring algorithm: it extracts stemmed keywords from the prompt and prior context, strips stop words, then scores each tool in `REGISTRY` by matching stems against tool names (weight 3) and descriptions (weight 2). The top 8 candidates are passed to the LLM for final intent classification.

**Hard-coded fast paths** bypass the LLM for known patterns: prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately trigger `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) and tool-creation cues (`make a tool`, `scaffold a tool`) are also handled deterministically before any model call.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is **redacted** via `redact_text()` before indexing to strip secrets.

Incremental sync uses a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`). On each run, only files whose content digest has changed are re-indexed. Stale entries (files deleted since last sync) are detected and removed from Qdrant. A `reset=True` flag forces a full rebuild.

Wiki documents are collected via SSH (`run_ssh`) to the OtterWiki host, executing a Python one-liner that walks the repository and outputs JSON. This keeps the wiki index in sync without requiring a local clone.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the tier classification, intent, and matched tools, then routes the prompt to the appropriate model endpoint or tool execution loop.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines **file watchers** that trigger wiki page regeneration when source files change. The Tier-0 architecture page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files mark the corresponding wiki slug (`architecture/02-rag-and-triage.md`) for re-generation, ensuring documentation stays current with code.

### Key Endpoints & Configuration

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | OpenAI-compatible 3B model endpoint |
| `RAG_URL` | `config.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `config.py` | OtterWiki server hostname/IP |
| `REGISTRY` | `tools/__init__.py` | All registered tool definitions |

The router model is discovered dynamically at runtime: `capability_gate.py` queries `ROUTER_URL/models` and caches the first model ID, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational context that feeds into triage decisions about which cluster state to query.

## Learning Corner: Acronyms (TLAs

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:14 AM EST.*
