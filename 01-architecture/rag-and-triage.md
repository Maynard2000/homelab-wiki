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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, `service`) force CODE. Short prompts (≤ 4 words) with no known targets default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt needs live cluster data or tool execution. It uses a **structured JSON prompt** (`GATE_PROMPT`) that instructs the 3B model to return:

```json
{"intent": "REASONING|ACTION_AVAILABLE|ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

**Intent categories:**

- **REASONING** — Pure conceptual, math, or standalone coding help needing no live data.
- **ACTION_AVAILABLE** — Request to scan, audit, inspect, or read live state where a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no tool can perform (hardware control, external API).

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The function `_top_candidates()` performs a lightweight **stem-based keyword match** against the tool registry — scoring tool names (weight 3) and descriptions (weight 2) against prompt and context word stems, returning the top 8 candidates.

**Hardcoded shortcuts** bypass the LLM for known patterns: prompts containing `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected for staged tool creation flows.

The router model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is **redacted** via `redact_text()` before indexing.

Incremental updates use a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`). Files whose digest hasn't changed are skipped. Deleted files are detected by comparing previous vs. current hash keys and removed from the index. A `reset=True` flag forces a full rebuild.

Wiki documents are collected via SSH (`run_ssh`) to the wiki host, executing an inline Python script that walks the repository and outputs JSON.

### Wiki Planner Integration

`_wiki_planner.py` defines **watch lists** that map source files to wiki slugs. For example, changes to `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, or `sync_rag.py` trigger regeneration of the `architecture/02-rag-and-triage` wiki page. This ensures documentation stays synchronized with code.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference (`/chat/completions`, `/models`) |
| `RAG_URL` | HTTP | Qdrant vector DB (`/index` for sync) |
| `WIKI_HOST` | SSH | OtterWiki document retrieval |

All endpoints are configured in `config.py` and resolved at import time.

### File Dependencies

The core pipeline files live under `RUNNER_DIR`:

- `router_triage.py` — imports `config.ROUTER_URL`
- `capability_gate.py` — imports `config.ROUTER_URL`, `tools.REGISTRY`
- `history_budget.py` — context window management
- `runner.py` — final dispatch
- `tools/sync_rag.py` — imports `config.RAG_URL`, `config.WIKI_HOST`, `tools._exec`

### Wiki Watch Triggers

The `_wiki_planner.py` watches these files for the RAG & Triage architecture page:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

Changes to `tools/` directory trigger the Tool Registry wiki page. Changes to `inventory.json`, `profile_infra.yaml`, or `config.py` trigger the 3-Tier Architecture page.

### Telemetry

`telemetry_payload.py` tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:40 AM EST.*
