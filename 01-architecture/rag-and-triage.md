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

**Layer 1 — Explicit directives.** User-supplied `@` tags override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no rule matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the gate evaluates whether the prompt requires live cluster actions. It uses a **candidate-matching** approach:

- **`_top_candidates(prompt, context, k=8)`** performs stem-based keyword scoring against the `REGISTRY` tool table. Current-prompt stems score 3× in tool names and 2× in descriptions; context stems score 1×. The top 8 candidates are returned.
- **`evaluate_capability_gate()`** applies fast-path rules before LLM classification:
  - If `rag_search` is registered and the prompt mentions `lesson`, `oom`, `incident`, or `root cause`, it auto-routes to `rag_search`, `read_file`, `grep_repo`.
  - If `curate_wiki` is registered and wiki-related keywords appear, it routes accordingly.
  - Create-tool confirmation cues (`yes`, `confirm`, `go ahead`) are detected from `prev_assistant` context.
- The **GATE_PROMPT** instructs the 3B model to return strict JSON with `intent`, `matched_tools`, `mutating` (boolean), and `missing_capability`.
- **`_get_router_model()`** queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files (present in cache but absent on disk) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

**Filtering rules:** only `.md`, `.yaml`, `.yml`, `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. `inventory.json` and `static/sw.js` are explicitly excluded. All text passes through `redact_text()` before indexing.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list alongside `runner.py` and `web.py`, this module ensures conversation history stays within the model's token budget, trimming older messages as needed.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible LLM (3B triage/gate) |
| `RAG_URL` | Qdrant vector DB (`/index` endpoint) |
| `WIKI_HOST` | OtterWiki node (SSH for doc collection) |

All three are defined in `config.py`. The router URL exposes `/chat/completions` and `/models`. The RAG URL exposes `/index` for document upsert.

### Wiki Planner Integration

`_wiki_planner.py` defines which files trigger regeneration of specific wiki pages. The `architecture/02-rag-and-triage.md` page watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. Changes to any of these files flag the page for re-synthesis with RAG context from the query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`.

### Telemetry

`telemetry_payload.py` tags nodes with `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — providing operational visibility into which tier handles requests.

### Data Flow Summary

```
User Prompt
  → router_triage.py (CHAT / CODE / STRATEGY)
  → capability_gate.py (REASONING / ACTION_AVAILABLE / ACTION_MISSING)
  → history_budget.py (trim context)
  → runner.py (dispatch to model or tool)
      ↳ rag_search → Qdrant (synced by sync_rag.py)
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt so the LLM answers from real data. |
| **Qdrant** |

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:14 AM EST.*
