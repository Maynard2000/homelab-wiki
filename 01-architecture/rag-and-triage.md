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

**Layer 1 — Explicit directives.** User-supplied `@` tags override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A curated list of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Tool-oriented keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE.

**Layer 3 — Short-prompt heuristic.** If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.

**Layer 4 — LLM fallback.** The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. If the LLM call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It uses a **structured JSON prompt** (`GATE_PROMPT`) that instructs the 3B model to return:

```json
{"intent": "REASONING|ACTION_AVAILABLE|ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

**Intent categories:**

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live data.
- **ACTION_AVAILABLE** — Request to scan, audit, inspect, or read live state where a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The function `_top_candidates()` performs **stem-based keyword matching** against the tool registry. It extracts words ≥ 3 characters (minus stopwords), stems them to 5 characters, and scores each tool by name/description overlap. Current-prompt stems score 2–3× higher than context stems. The top 8 candidates are passed to the LLM for final intent classification.

**Special-case shortcuts** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `root cause`) auto-route to `rag_search`, `read_file`, `grep_repo`. Tool-creation confirmation cues (`yes`, `confirm`, `go ahead`) are detected from `prev_assistant` context.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. All text passes through `redact_text()` before indexing.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed since the last run are re-indexed. Stale entries (files deleted from source) are detected and removed. A `reset=True` flag forces a full rebuild.

The wiki collection step SSHes into `WIKI_HOST`, runs a Python one-liner to collect all `.md` files as JSON, then parses and redacts the output. The `_rag_node_label()` helper resolves the RAG host's IP to a human-readable `hostname (IP)` label using `inventory.json`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + indexing |
| `WIKI_HOST` | SSH | OtterWiki repo access |

`ROUTER_URL` exposes `/models` (model discovery) and `/chat/completions` (inference). `RAG_URL` exposes `/index` for document upsertion.

### Wiki Planner Integration

The `_wiki_planner.py` module defines **watch lists** for automated wiki regeneration. The `architecture/02-rag-and-triage.md` page watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. When any watched file changes, the planner triggers a RAG query (`"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`) and regenerates the wiki page from canonical source files.

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `classify_tier()` assigns CHAT/CODE/STRATEGY.
3. `evaluate_capability_gate()` determines intent and matched tools.
4. If `ACTION_AVAILABLE`, the runner dispatches tool calls from `REGISTRY`.
5. `history_budget.py` trims conversation history to fit the context window.
6. The final prompt (system + history + user) is sent to the routed model.

The `sync_rag` tool runs independently, typically triggered manually or via scheduled maintenance, to keep the vector index fresh.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:12 PM EST.*
