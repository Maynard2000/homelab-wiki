# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the [Tier-0](/glossary#tier-0) intelligence layer of **lab-runner**. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

---

## 2. Configuration & Components

### router_triage.py — Tier Classification

The `classify_tier(prompt)` function uses explicit model-mention shortcuts and keyword heuristics:

- **`@router` / `@3b`** → `CHAT` — trivial or conversational.
- **`@14b` / `@7b` / `@tactician`** → `CODE` — coding-focused tasks.
- **`@32b` / `@35b` / `@strategist` / `@architect` / `@think`** → `STRATEGY` — deep reasoning.
- **Trivial greetings** (`hi`, `hello`, `thanks`, `ok`, etc.) → `CHAT`.
- **Default** — all substantive requests fall through to `STRATEGY`, routing to the AI Architect (agx-orin) for grounded reasoning and tool accuracy.

This "default-to-strategy" design ensures no complex prompt accidentally lands on the small model.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function performs multi-stage matching:

1. **Create-tool detection** — Checks for explicit tool-creation cues (`"make a tool"`, `"scaffold a tool"`, etc.) or confirmation of a previously offered `create_tool` action. Returns `ACTION_AVAILABLE` with `mutating: True`.
2. **Mutation confirmation** — If the previous assistant message offered a mutating action (`"Ready to execute this task. Please confirm"`), and the user replies with a confirmation word (`yes`, `confirm`, `go ahead`, `do it`, `proceed`), the gate re-evaluates the original prompt and marks it `mutating: True`.
3. **Direct tool-name matching** — Scans the prompt for exact tool names present in `REGISTRY` using word-boundary regex.
4. **Stem-based fuzzy scoring** — For tools not directly matched, it extracts meaningful words (≥3 chars, minus stop words), truncates to 5-character stems, and scores each tool by how many stems appear in the tool's name and description. Top-scoring tools (up to 6) are appended.
5. **Core grounding tools** — A fixed set of always-included tools ensures the model can always ground its answers:

| Core Grounding Tool | Purpose |
|---------------------|---------|
| `read_inventory` | Read cluster inventory |
| `read_file` | Read arbitrary files |
| `repo_map` | Repository structure map |
| `grep_repo` | Search repo contents |
| `rag_search` | Vector-indexed doc search |
| `wiki_search` | Wiki page search |
| `find_tool` | Discover available tools |
| `search_output` | Search past outputs |
| `read_output` | Read past outputs |

The function returns a dict with `intent`, `matched_tools`, `mutating` (boolean), and `missing_capability`.

### Tool Registry (`tools/__init__.py`)

The `REGISTRY` dict is the single source of truth for all available tools. Each entry maps a tool name to metadata including a `desc` field used in stem-based scoring. The `MUTATING_TOOLS` set (imported from `harness_policy`) identifies tools that change state and require confirmation before execution.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token limit, ensuring the system prompt, tool results, and recent messages all fit without truncation.

---

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a watch list for the core pipeline files:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

Changes to any of these trigger a wiki regeneration pass, keeping documentation in sync with code.

### Archived Tools

Several legacy tools have been moved to `lab-runner/tools/_archived/`:

- `check_docker.py`
- `code_audit_indexer.py`
- `scan_source_directories.py`
- `subnet_readonly_inspector.py`

These are no longer active in the `REGISTRY` and will not appear in tool matching.

### Active Tool Modules

Recent additions and updates include:

- `cluster_health.py` — Cluster health checks
- `grep_repo.py` — Repository content search
- `_ingest_worker.py` — RAG ingestion worker

### ee-kanban-runner Tools

The `ee-kanban-runner` project maintains its own tool set (`dom_verify.py`, `architect_ops.py`, `contract_ops.py`, `rca_ops.py`) separate from lab-runner's registry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU resources from large ones. |
| **Tier-0** | The first processing stage; the initial triage/routing layer before any heavy model runs. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt for grounded answers. |
| **REGISTRY** | The Python dict mapping tool names to metadata; the authoritative list of all callable tools. |
| **MUTATING_TOOLS** | A set of tool names that modify state (write, delete, restart); these require explicit user confirmation. |
| **Intent** | The capability gate's classification: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools matched), or `ACTION_MISSING` (user wants something no tool can do). |
| **Stem-based scoring** | A lightweight fuzzy-match technique: words are truncated to 5 characters and scored against tool names/descriptions to find relevant tools without exact name matches. |
| **Core grounding tools** | A fixed set of tools always included in `matched_tools` so the model can always read files, search repos, and query the vector store. |
| **ROUTER_URL** | The OpenAI-compatible API endpoint for the lightweight 3B routing model, shared by triage and capability gate. |
| **Qdrant** | The vector database used to store and query document embeddings for RAG. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:34 AM EST.*
