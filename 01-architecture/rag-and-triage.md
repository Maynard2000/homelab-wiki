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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Short prompts (≤ 4 words) with no known hostnames or file extensions default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `wiki`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call fails or times out (2.5 s), a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the gate evaluates whether the prompt needs live cluster data or tools:

- **`_top_candidates()`** performs a lightweight TF-style scoring pass against the `REGISTRY` dictionary. It extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 candidate tools with descriptions.
- **`_get_router_model()`** queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct`.
- **`evaluate_capability_gate()`** sends a structured prompt to the router model requesting strict JSON output with four fields:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | Does the prompt need tools? |
| `matched_tools` | list of tool names | Which registry tools apply |
| `mutating` | `true` / `false` | Will state be changed? |
| `missing_capability` | string or `null` | What's unavailable? |

**Pre-emptive shortcuts** bypass the LLM call for known patterns: incident-related keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) auto-route to `rag_search`, `read_file`, and `grep_repo`. Tool-creation flows (`create_tool`, `make a tool`) and confirmation sequences (`yes`, `confirm`, `go ahead`) are also handled deterministically.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each file's content is **redacted** via `redact_text()` before indexing.

**Incremental updates** use a SHA-256 hash cache stored at `~/.cache/raphael_rag_hashes.json`. On each run, only files whose digest has changed are re-indexed. Deleted files (present in the old cache but absent from the current scan) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

The index endpoint is derived from `RAG_URL` (configured in `config.py`), and the wiki host is resolved via `WIKI_HOST` with node labels looked up from `inventory.json`.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the tier classification, intent assessment, and matched tools, then routes the prompt to the appropriate model endpoint or executes tool calls in a loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Config Key | Protocol |
|---------|-----------|----------|
| Router LLM | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant vector DB | `RAG_URL` | HTTP REST |
| OtterWiki | `WIKI_HOST` | SSH |

All URLs are defined in `config.py`. The router endpoint must expose both `/models` (for model discovery) and `/chat/completions` (for inference).

### Wiki Planner Watch Paths

The `_wiki_planner.py` module tracks file changes to trigger wiki regeneration. The RAG/triage page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files flag the `architecture/02-rag-and-triage` wiki page for update.

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational context that the capability gate can reference during routing decisions.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (context trim)
  → runner.py (dispatch to model or tool loop)
  → [optional] rag_search → Qdrant (via sync_rag.py index)
```

## Learning Corner: Acronyms (TLAs)

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:15 PM EST.*
