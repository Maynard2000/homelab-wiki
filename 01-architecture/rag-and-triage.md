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

**Layer 2 — Keyword triggers.** A set of `strat_triggers` (architect, refactor, surgery, multi-file, diagnose, root cause, strategy, design, ansible, playbook, systemd) forces STRATEGY. A set of `tool_triggers` (hardware, ram, status, scan, check, deploy, git, gpu, etc.) forces CODE.

**Layer 3 — Short-prompt heuristic.** If the prompt is ≤ 4 words and contains no known target (hostnames, file extensions, cluster names), it's classified as CHAT.

**Layer 4 — LLM fallback.** The prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for one of the three tier words.

**Layer 5 — Default.** If the LLM call fails, a final keyword check returns STRATEGY or CODE as a safe default.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster actions:

- **`_get_router_model()`** — Queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct`.
- **`_top_candidates(prompt, context, k=8)`** — Scores tools from `REGISTRY` using stem-matching against the prompt and context. Current-prompt stems score 3× in tool names, 2× in descriptions; context-only stems score 1×. Returns the top 8 candidates.
- **`evaluate_capability_gate()`** — Constructs a structured JSON prompt (`GATE_PROMPT`) asking the 3B model to classify intent into `REASONING`, `ACTION_AVAILABLE`, or `ACTION_MISSING`, list matched tools, flag `mutating` operations, and identify missing capabilities.

The gate also includes **hard-coded fast paths**: incident-related keywords (lesson, OOM, root cause) auto-route to `rag_search`, `read_file`, and `grep_repo`; wiki-curation keywords route to `curate_wiki`. Confirmation cues ("yes", "confirm", "go ahead") are detected from previous assistant messages to handle multi-turn tool staging.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Incremental updates use a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`) — only files whose content digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from the index. All text passes through `redact_text()` before indexing.

### _wiki_planner.py — Wiki Sync Watchers

The wiki planner defines file watchers that trigger re-sync when key files change. For the architecture page (`architecture/02-rag-and-triage.md`), it watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + indexing |
| `WIKI_HOST` | SSH | Remote OtterWiki repo access |

### Configuration

All URLs are imported from `config.py`. The `RAG_INDEX_URL` is derived as `{RAG_URL}/index`. The tool registry (`tools/REGISTRY`) is a Python dict mapping tool names to metadata (description, handler).

### Wiki Sync Playbook Integration

The `_wiki_planner.py` module integrates with the wiki sync system. Each page definition includes a `slug`, `rag_query` for semantic search, source `files` to read, and a `watch` list for change detection. The RAG pipeline page uses the query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"` to pull relevant context.

### Telemetry

The `telemetry_payload.py` module tags nodes with role badges (`CONTROL PLANE` for master, `WORKER` for others) based on inventory metadata, ensuring the capability gate can distinguish control-plane vs. worker contexts.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. VRAM isolation means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt for grounded answers. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **Tier-0** | The first processing layer — lightweight routing/triage before any heavy model inference. |
| **3B / 14B / 32B** | Model parameter counts (3 billion, 14 billion, 32 billion). Smaller = faster but less capable. |
| **CHAT / CODE / STRATEGY** | The three triage tiers: casual conversation, single-file/script tasks, and complex multi

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:03 AM EST.*
