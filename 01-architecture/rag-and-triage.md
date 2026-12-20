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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words.

**Layer 4 — Hard fallback.** If the LLM call fails or times out (2.5 s), strategy triggers are re-checked; otherwise the prompt defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage, `evaluate_capability_gate()` runs a second classification pass:

- **Candidate selection** (`_top_candidates`): A lightweight TF-style scorer matches prompt words (with 5-char stemming) against tool names and descriptions in `REGISTRY`. The top 8 candidates are passed to the LLM.
- **Intent classification**: The 3B model returns strict JSON with `intent`, `matched_tools`, `mutating` (bool), and `missing_capability`.
- **Fast-path overrides**: Hard-coded rules bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`. Tool-creation confirmations (`"yes"`, `"confirm"`, `"go ahead"`) are detected via `prev_assistant` context.
- **Model discovery**: `_get_router_model()` queries `ROUTER_URL/models` at first call and caches the result, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

**Incremental logic**: SHA-256 hashes (first 16 hex chars) of each document are cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from the index. A `reset=True` flag forces a full rebuild.

**Filtering**: Only `.md`, `.yaml`, `.yml`, and `.py` files are collected. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. All text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list alongside the core pipeline files, `history_budget.py` ensures conversation history is trimmed to fit within the model's token limit before dispatch.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible API for 3B triage/gate model |
| `RAG_URL` | Qdrant vector DB (`/index` endpoint for sync) |
| `WIKI_HOST` | SSH target for OtterWiki repo scraping |

All three are defined in `config.py` and imported by the respective modules.

### Wiki Planner Integration

`_wiki_planner.py` defines the RAG query and file watch list for this subsystem's documentation page (`architecture/02-rag-and-triage.md`). It watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files trigger a wiki regeneration cycle, keeping documentation in sync with code.

### Tool Registry Dependency

`capability_gate.py` imports `REGISTRY` from `tools/__init__.py`. Every tool registered there (e.g., `rag_search`, `read_file`, `grep_repo`, `curate_wiki`, `sync_rag`) becomes a candidate for intent matching. Adding a new tool to the registry automatically makes it available to the capability gate without code changes to the gate itself.

### Execution Flow Summary

```
User Prompt
  → router_triage.classify_tier()     # CHAT / CODE / STRATEGY
  → capability_gate.evaluate_capability_gate()  # intent + tools
  → history_budget (trim context)
  → runner.py dispatch               # model or tool execution
```

The RAG pipeline runs independently via `sync_rag.run()`, typically triggered by a scheduled task or manual invocation, keeping the Qdrant index fresh for `rag_search` tool calls during conversation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the LLM prompt to ground answers in real data. |
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory so large models aren't competing for space. |
| **TF** | Term Frequency — a

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:27 AM EST.*
