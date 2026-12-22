# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the [Tier-0](/glossary#tier-0) intelligence layer of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

This script classifies every incoming prompt into one of three tiers using explicit user directives and heuristic fallback:

- **CHAT** — Triggered by `@router`, `@3b`, or trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`).
- **CODE** — Triggered by `@14b`, `@7b`, or `@tactician`.
- **STRATEGY** — Triggered by `@32b`, `@35b`, `@strategist`, `@architect`, or `@think`.

**Default behavior:** All substantive requests that don't match a directive or trivial-chat pattern are routed to **STRATEGY** (the AI Architect on `agx-orin`), ensuring grounded reasoning and tool accuracy by default.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function is the core decision engine. It returns a structured dict with four fields:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `ACTION_AVAILABLE` | A tool can handle this |
| `matched_tools` | list of tool names | Candidates selected |
| `mutating` | `True`/`False` | Will change state? |
| `missing_capability` | string or `None` | Gap description |

The matching logic operates in three phases:

1. **Explicit tool creation** — Detects cues like `"make a tool"`, `"build a tool"`, `"scaffold a tool"` or confirmation of a previously offered `create_tool` action. Returns immediately with `mutating: True`.

2. **Confirmation replay** — If the previous assistant message offered a mutating action (`"Ready to execute this task. Please confirm"`), and the user replies with a confirmation word (`yes`, `proceed`, `do it`, `go ahead`), the gate re-evaluates the *previous user prompt* and marks the result as mutating.

3. **Stem-based fuzzy matching** — For all other prompts, it:
   - Extracts words ≥3 chars, removes stop words (`the`, `and`, `for`, `with`, etc.).
   - Stems words to 5 characters for partial matching.
   - Scores each tool in `REGISTRY` by stem overlap against tool name + description.
   - Selects the top 6 scored tools not already matched.
   - Always appends **core grounding tools** (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) to ensure the model has filesystem and knowledge access.

The `MUTATING_TOOLS` set (imported from `harness_policy`) determines whether any matched tool will alter cluster state, enabling confirmation gates before destructive operations.

### Tool Registry (`tools/__init__.py`)

The `REGISTRY` dict maps tool names to metadata (description, handler). Tools are organized under `lab-runner/tools/` with archived tools moved to `_archived/`. Active tools include:

| Tool | Purpose |
|------|---------|
| `read_file` | Read files from cluster |
| `repo_map` | Map repository structure |
| `grep_repo` | Search repo contents |
| `inspect_docker` | Docker container inspection |
| `cluster_health` | Cluster status check |
| `ingest_reference` | Add docs to RAG index |

Archived tools (`check_docker.py`, `code_audit_indexer.py`, `scan_source_directories.py`, `subnet_readonly_inspector.py`) are preserved but no longer registered.

### Wiki Planner (`_wiki_planner.py`)

The wiki planner defines page slugs with associated RAG queries, file watches, and source file lists. It monitors changes to `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py` to trigger documentation updates.

---

## 3. Deployment & Wiring

### Ports & Endpoints

- **ROUTER_URL** — Configured in `config.py`, points to the OpenAI-compatible endpoint serving `qwen2.5-3b-instruct`. Used by both triage and capability gate for `/chat/completions` calls.
- **Qdrant** — Vector database for RAG; populated by `sync_rag.py` and queried via `rag_search` tool.

### File Structure

```
lab-runner/
├── capability_gate.py
├── router_triage.py
├── history_budget.py
├── runner.py
├── config.py
├── harness_policy.py
└── tools/
    ├── __init__.py        # REGISTRY definition
    ├── read_file.py
    ├── repo_map.py
    ├── grep_repo.py
    ├── inspect_docker.py
    ├── cluster_health.py
    ├── ingest_reference.py
    ├── sync_rag.py
    ├── _wiki_planner.py
    ├── _ingest_worker.py
    └── _archived/
```

### Ingestion Worker

`_ingest_worker.py` handles background RAG ingestion, processing documents into the Qdrant vector store. It's invoked by `ingest_reference.py` when new documentation needs indexing.

### Watch & Reload

The wiki planner's `watch` lists ensure that modifications to core pipeline files (`capability_gate.py`, `router_triage.py`, etc.) trigger re-evaluation of documentation pages, keeping the wiki synchronized with code changes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — GPU memory. "VRAM isolation" means keeping small models on GPU while larger models load only when needed. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt for grounded answers. |
| **TTLA** | Tier-0 Lightweight LLM — the 3B routing model that triages before heavier models activate. |
| **REGISTRY** | The Python dict in `tools/__init__.py` mapping tool names to metadata and handlers. |
| **MUTATING_TOOLS** | A set defined in `harness_policy.py` listing tools that change system state (require confirmation). |
| **CORE_GROUNDING_TO

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:05 AM EST.*
