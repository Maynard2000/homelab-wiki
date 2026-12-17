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

**Layer 2 — Keyword triggers.** A curated list of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no keyword rule fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or times out (2.5 s), a final keyword check applies; the fallback default is CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects the tier, the capability gate determines *what kind of action* is needed:

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — The request requires scanning, auditing, or reading live state, and a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — The user commands an action no registered tool can perform.

The gate also sets a **`mutating`** flag (true only for explicit write/edit/deploy/delete/commit requests) and identifies `missing_capability` when no tool matches.

**Candidate selection** uses a lightweight TF-style scoring function (`_top_candidates`): it extracts stemmed keywords from the prompt and prior context, scores each tool in `REGISTRY` by name and description overlap, and returns the top 8 matches. These candidates are injected into the gate prompt so the 3B model can reason about tool availability without seeing the full registry.

**Hard-coded shortcuts** bypass the LLM for common patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected to handle multi-turn tool staging flows.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path | Content |
|--------|------|---------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `WIKI_HOST` (SSH) | `.md` files from repo |

Incremental updates are tracked via SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Files whose digest hasn't changed are skipped. Deleted files are detected by comparing previous vs. current hash keys and removed from the index. A `reset=True` flag forces a full rebuild. Sensitive content is redacted via `redact_text()` before indexing.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the tier, intent, and matched tools, then routes the prompt to the appropriate model endpoint or executes tool calls in a loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Endpoint | Role |
|---------|----------|------|
| Router (3B) | `ROUTER_URL` | OpenAI-compat `/chat/completions`, `/models` |
| Qdrant | `RAG_URL` | Vector store `/index` endpoint |
| OtterWiki | `WIKI_HOST` | SSH to `/opt/otterwiki/app-data/repository` |

All URLs are defined in `config.py`. The router model name is discovered dynamically at runtime via `GET /models`, falling back to `qwen2.5-3b-instruct`.

### Wiki Planner Integration

`_wiki_planner.py` defines watched file sets for automated wiki regeneration. The `architecture/02-rag-and-triage.md` page watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. Changes to any of these trigger a RAG query (`capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings`) and regenerate the page from canonical source files.

### Tool Registry

Tools are registered in `tools/REGISTRY` (a dict of name → metadata with `desc` field). The capability gate reads this registry at import time. The `sync_rag` tool itself is registered with `TOOL_NAME = "sync_rag"` and is discoverable by the gate for documentation-related queries.

### Execution Flow

```
User prompt
  → router_triage.classify_tier()     # CHAT | CODE | STRATEGY
  → capability_gate.evaluate_capability_gate()  # intent + tools
  → history_budget (trim context)
  → runner.py dispatch               # model or tool loop
```

The RAG pipeline runs independently (manually or via `sync_rag` tool call), keeping the Qdrant index fresh so `rag_search` returns current documentation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory; "VRAM isolation" means keeping small models on separate GPU memory from large ones |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:27 PM EST.*
