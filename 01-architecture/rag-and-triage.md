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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword triggers.** A `strat_triggers` tuple catches architecture, refactor, surgery, multi-file, diagnose, root-cause, strategy, design, ansible, playbook, and systemd keywords → STRATEGY. A `tool_triggers` tuple catches hardware, status, scan, check, deploy, git, rag, wiki, log, restart, and similar operational terms → CODE.

**Layer 3 — Short-prompt heuristic.** If the prompt is ≤ 4 words and contains no known target hostnames or file extensions, it's classified as CHAT.

**Layer 4 — LLM fallback.** The prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for CHAT, CODE, or STRATEGY.

**Layer 5 — Final fallback.** If the LLM call fails, a second keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt needs live cluster data or tool invocation. It uses a **GATE_PROMPT** sent to the same 3B model, requesting strict JSON output:

```json
{"intent": "REASONING|ACTION_AVAILABLE|ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

**Intent categories:**

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live data.
- **ACTION_AVAILABLE** — Request to scan, audit, check, inspect, read, or list live state where a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The `_top_candidates()` function performs **stem-based keyword matching** against the tool registry. It extracts words ≥ 3 characters (excluding stop words), stems them to 5 characters, and scores each tool by name-match weight (3) and description-match weight (2). The top 8 candidates are passed to the LLM for final intent classification.

**Hard-coded shortcuts** bypass the LLM for known patterns: `rag_search` is auto-matched for incident/lesson/OOM queries; `curate_wiki` is matched for wiki-related requests; tool creation flows detect `create_tool` cues and confirmation phrases.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is **redacted** via `redact_text()` before indexing.

**Incremental updates** use SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed since the last run are re-indexed. Stale entries (files deleted since last sync) are detected and removed. A `reset=True` flag forces a full rebuild.

The index endpoint is derived from `RAG_URL` (configured in `config.py`), and the wiki host is resolved via `WIKI_HOST` with hostname lookup from `inventory.json`.

### history_budget.py — Context Window Management

Referenced in `_wiki_planner.py` watch lists and the runner pipeline, `history_budget.py` ensures conversation history stays within the model's token limit by trimming or summarizing prior turns before dispatch.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B triage + gate inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + index |
| `WIKI_HOST` | SSH | OtterWiki repo file collection |

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines **watch lists** that trigger wiki page regeneration when source files change. The `architecture/02-rag-and-triage.md` page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files flag the wiki page for re-sync via the RAG pipeline.

### Configuration Dependencies

All components import from `config.py`:

- **`ROUTER_URL`** — Base URL for the OpenAI-compatible inference server (used by both triage and capability gate).
- **`RAG_URL`** — Qdrant server endpoint for vector operations.
- **`WIKI_HOST`** — Hostname/IP of the OtterWiki instance for SSH-based document collection.

The tool registry (`tools/REGISTRY`) is imported by `capability_gate.py` to match user intent against available tools. Each registry entry provides a `desc` field used in candidate scoring.

### Telemetry

The `telemetry_payload.py` module tags nodes with role badges (`CONTROL PLANE` for master, `WORKER` for others), which can inform routing decisions in multi-node deployments.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:00 PM EST.*
