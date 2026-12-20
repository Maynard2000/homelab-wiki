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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier word. On timeout or error, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

- **`REASONING`** — Purely conceptual; no live cluster data needed.
- **`ACTION_AVAILABLE`** — A tool in the registry can fulfill the request.
- **`ACTION_MISSING`** — The user wants something no tool can do.
- **`mutating`** — `true` only if the user explicitly asks to write, deploy, restart, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scorer: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 tools. This avoids expensive embedding lookups at gate time.

**Hard-coded shortcuts** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected to handle multi-turn tool staging flows.

The gate model is resolved dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

`sync_rag.py` builds and incrementally updates the **Qdrant** vector store from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is **redacted** via `redact_text()` before indexing to strip secrets.

**Incremental sync** uses a SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`). Only files whose content hash changed since the last run are re-indexed. Deleted files are detected by comparing old vs. new hash keys and removed from the index. A `reset=True` flag forces a full rebuild.

Wiki documents are collected by SSH-ing into `WIKI_HOST` and running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files, returning JSON over stdout.

### history_budget.py — Context Window Management

Referenced in the wiki planner watch list and imported by `runner.py`, `history_budget.py` trims conversation history to fit within the model's token limit, ensuring the system prompt and current user message always have room.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Role |
|----------|----------|------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B triage + gate model |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + indexing |
| `WIKI_HOST` | SSH | OtterWiki repo access |

All three are defined in `config.py` and consumed by the respective modules.

### Wiki Planner Integration

`_wiki_planner.py` defines a declarative map of wiki pages to their source files and RAG queries. The `architecture/02-rag-and-triage` page watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py` — any change triggers a wiki regeneration pass.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (trim context)
  → runner.py (dispatch to model or tool)
  → [optional] rag_search → Qdrant (via RAG_URL)
```

The RAG index is refreshed independently via `sync_rag.py`, which can be invoked as a tool call or scheduled. It ensures that `rag_search` results reflect the latest state of IaC repos, runner code, and wiki documentation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — GPU memory. VRAM isolation means keeping small models on GPU while offloading or swapping larger ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt for grounded answers. |
| **TF** | Term Frequency — a simple keyword-counting method used here for fast candidate tool scoring without embeddings. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:32 PM EST.*
