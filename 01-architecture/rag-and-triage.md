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

**Layer 1 — Explicit directives.** User-supplied `@` tags override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A tuple of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT. Tool-related keywords (`hardware`, `ram`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `gpu`, etc.) route to CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On timeout or failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/__init__.py`) to produce a structured JSON verdict:

- **`REASONING`** — Purely conceptual; no live cluster data needed.
- **`ACTION_AVAILABLE`** — Requires live data and a matching tool exists.
- **`ACTION_MISSING`** — User requests an action no tool can perform.

The `_top_candidates()` function performs a lightweight TF-style match: it extracts stemmed words (first 5 chars for words ≥ 6) from the prompt and prior context, scores each tool's name and description against those stems (name matches weighted 3×, description 2×), and returns the top 8 candidates. These candidates are injected into the `GATE_PROMPT` sent to the 3B model for final classification.

**Mutation detection** is explicit: the `mutating` flag is set `true` only when the user asks to write, save, edit, restart, deploy, create, delete, or commit. The gate also handles **confirmation flows** — if the previous assistant message contains phrases like `"ready to execute this task. please confirm"`, the gate recognizes the user's `"yes"` / `"confirm"` / `"go ahead"` as approval.

**Hardcoded fast-paths** bypass the LLM for known patterns: prompts mentioning `"lesson"`, `"oom"`, `"incident"`, or `"root cause"` auto-match `rag_search`, `read_file`, and `grep_repo`. Wiki curation keywords trigger `curate_wiki` if registered.

### sync_rag.py — RAG Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is **redacted** via `redact_text()` before indexing.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Stale entries (files deleted since last sync) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

The wiki collection runs a remote Python one-liner over SSH (`run_ssh`) against `/opt/otterwiki/app-data/repository`, collecting all `.md` files as JSON.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the tier classification and capability gate verdict, selects the appropriate model endpoint, and executes the prompt or tool call.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible 3B model server |
| `RAG_URL` | Qdrant vector DB (`/index` endpoint) |
| `WIKI_HOST` | OtterWiki node (SSH access) |

All three are defined in `config.py`. The router endpoint exposes `/models` (for model discovery) and `/chat/completions` (for inference). The RAG endpoint exposes `/index` for document upserts.

### Wiki Planner Integration

`_wiki_planner.py` defines which files to watch for each wiki page. The architecture page (`architecture/02-rag-and-triage.md`) watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. Changes to any of these trigger a wiki regeneration with the relevant source files as context.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (context trim)
  → runner.py (dispatch to model or tool)
  → [optional] rag_search → Qdrant (via RAG_URL)
```

The entire Tier-0 pipeline runs on the **control plane** node. The 3B model is served locally, keeping VRAM usage minimal and ensuring routing decisions complete in under 3 seconds (2.5s timeout on triage, 2.0s on model discovery).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:24 PM EST.*
