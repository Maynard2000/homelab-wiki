# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **Capability [Gate](/glossary#gate)** subsystem is the [Tier-0](/glossary#tier-0) intelligence layer of **lab-runner**. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

The `classify_tier(prompt)` function uses a two-phase strategy:

**Explicit directives** — Users can override routing with `@`-prefixed tags:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Heuristic fallback** — Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) map to CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function returns a dict with four keys: `intent`, `matched_tools`, `mutating`, and `missing_capability`.

**Intent classification rules:**

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — Any request to scan, audit, check, verify, inspect, read, or list live state where a tool in `CANDIDATE_TOOLS` matches.
- **ACTION_MISSING** — User commands an external action or hardware control that no tool can perform.

**Tool matching logic** proceeds in three passes:

1. **Explicit name match** — Regex word-boundary search of prompt against all `REGISTRY` tool names.
2. **Stem-based fuzzy scoring** — Words ≥3 chars (minus a stop-word list) are stemmed to 5 characters and scored against tool names and descriptions. Top 6 candidates are appended.
3. **Core grounding injection** — A fixed set of `CORE_GROUNDING_TOOLS` (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) are always included if registered.

**Mutation detection** — The gate imports `MUTATING_TOOLS` from `harness_policy`. If any matched tool appears in that set, `mutating` is set to `True`, triggering a confirmation flow before execution.

**Confirmation flow** — The gate tracks conversational state via `prev_assistant` and `prev_user` strings. If the assistant previously offered a mutating action (`"ready to execute this task. please confirm"`), and the user replies with a confirmation cue (`yes`, `confirm`, `go ahead`, `do it`, `proceed`, etc.), the gate re-evaluates the original prompt and returns `ACTION_AVAILABLE` with `mutating: True`. Similarly, tool creation offers (`"via create_tool if you confirm"`) are tracked and confirmed.

### Tool Registry

The `REGISTRY` (imported from `tools/__init__.py`) is a dictionary mapping tool names to metadata including a `desc` field. The wiki planner watches the `tools/` directory and generates a complete tool table via `_tool_table()` for documentation sync.

### history_budget.py

Manages context window allocation to keep total token count within model limits, trimming older conversation turns as needed.

---

## 3. Deployment & Wiring

### File Layout

All core modules live under the `lab-runner/` directory:

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context budget |
| `runner.py` | Prompt dispatch |
| `web.py` | Web interface |
| `config.py` | Shared config (`ROUTER_URL`) |
| `harness_policy.py` | `MUTATING_TOOLS` set |
| `tools/sync_rag.py` | RAG index sync |

### Watch & Sync Configuration

The wiki planner (`_wiki_planner.py`) defines watch lists for automatic documentation sync. Key pages and their watched files:

- **Architecture page** watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`.
- **Tool Registry page** (`tools/03-tool-registry.md`) watches the entire `tools/` directory and pulls context from `router_triage.py`.

### RAG Pipeline

`sync_rag.py` indexes homelab documentation, wiki pages, and repo files into **Qdrant** (vector database). The `rag_search` tool queries this index at runtime, enabling grounded answers. The wiki planner also defines RAG queries for specific pages (e.g., `"3-tier asymmetric inference"` for the architecture overview).

### Model Endpoint

`ROUTER_URL` (defined in `config.py`) points to the OpenAI-compatible endpoint serving `qwen2.5-3b-instruct`. Both triage and capability gate calls hit this same endpoint, keeping VRAM footprint minimal. Larger models (14B, 32B+) are addressed separately by `runner.py` based on the tier classification result.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on GPU while offloading or swapping larger ones. |
| **Tier-0** | The first processing stage; lightweight routing/triage before heavier inference. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **Qdrant** | An open-source vector database used to store and query embeddings for RAG. |
| **REGISTRY** | The Python dict of all available tools and their metadata, imported from `tools/__init__.py`. |
| **MUTATING_TOOLS** | A set of tool names that modify state (write, delete, restart); triggers a confirmation prompt before execution. |
| **CORE_GROUNDING_TOOLS** | A fixed set of read-only tools always injected into matched results to ensure grounding capability. |
| **Intent** | The classification result: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools matched), or

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:47 PM EST.*
