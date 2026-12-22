# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **[Capability Gate](/glossary#capability-gate)** subsystem is the [Tier-0](/glossary#tier-0) intelligence layer of **lab-runner**. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

The `classify_tier(prompt)` function uses a two-pass strategy:

**Pass 1 — Explicit directives.** The user can override automatic routing by embedding a tag in the prompt:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Pass 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) map to CHAT. All other substantive requests default to **STRATEGY**, ensuring every non-trivial prompt reaches the AI Architect model on `agx-orin` for grounded reasoning and tool accuracy.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate(prompt)` function returns a dict with four keys: `intent`, `matched_tools`, `mutating`, and `missing_capability`. It operates in three phases:

**Phase 1 — Create-tool detection.** If the user says "make a tool", "build a tool", "new tool", etc., or confirms a prior offer (`"via create_tool if you confirm"`), the gate immediately returns `ACTION_AVAILABLE` with `create_tool` as the matched tool and `mutating: True`.

**Phase 2 — Confirmation replay.** If the previous assistant message offered a mutating action (`"ready to execute this task. please confirm"`) and the user replies with a confirmation cue (`yes`, `do it`, `proceed`, `go ahead`), the gate re-evaluates the *previous* user prompt to recover the original tool match, then returns `mutating: True`.

**Phase 3 — Stem-based fuzzy matching.** For all other prompts, the gate:

1. Extracts words ≥ 3 characters, removes stop words (`the`, `and`, `for`, `with`, …).
2. Stems words to 5 characters (for words ≥ 6 chars).
3. Scores every tool in `REGISTRY` by matching stems against the tool name (weight 3) and description (weight 2).
4. Takes the top 6 scored tools.
5. Always appends **CORE_GROUNDING_TOOLS** — `read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output` — ensuring grounding tools are always available.

The `mutating` flag is set to `True` if any matched tool appears in `MUTATING_TOOLS` (imported from `harness_policy`).

### Tool Registry

Tools are registered in `tools/` and imported via `from tools import REGISTRY`. Each entry carries a `desc` field used for stem matching. The registry is the single source of truth for what lab-runner can do.

### history_budget.py

Manages context window trimming so that conversation history stays within the token limit of the target model. It is watched alongside the core pipeline files for live reload.

---

## 3. Deployment & Wiring

### File Watch List

The wiki planner (`_wiki_planner.py`) watches these files for changes and triggers regeneration:

| Watch Group | Files |
|-------------|-------|
| Core pipeline | `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py` |
| Tool registry | `tools/` (entire directory) |

### Wiki Page Generation

The planner defines wiki slugs with associated RAG queries and source files. For example, the tool registry page (`tools/03-tool-registry.md`) uses the query `"Raphael tools registry capabilities SSH Ansible Docker wiki"` and pulls context from `router_triage.py` plus a dynamic `_tool_table()` call.

### Configuration

The `ROUTER_URL` is imported from `config.py` and points to the OpenAI-compatible endpoint serving the 3B triage model. The `MUTATING_TOOLS` set is imported from `harness_policy.py`, which defines which tools require user confirmation before execution.

### Key Imports & Dependencies

| Module | Provides |
|--------|----------|
| `config.py` | `ROUTER_URL` endpoint |
| `tools/` | `REGISTRY` dict of all tools |
| `harness_policy.py` | `MUTATING_TOOLS` set |
| `history_budget.py` | Context window management |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **Tier-0** | The first processing layer; the initial triage/routing stage before any heavy model runs. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt for grounded answers. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **REGISTRY** | A Python dict mapping tool names to metadata (description, etc.); the canonical list of all available tools. |
| **MUTATING_TOOLS** | A set of tool names that change state (write, delete, deploy); these require explicit user confirmation. |
| **CORE_GROUNDING_TOOLS** | A tuple of tools always included in matched results so the model can always read files, search, and query inventory. |
| **Stem matching** | A lightweight fuzzy-match technique: truncate words to 5 characters and check for substring overlap, avoiding the cost of full NLP tokenization. |
| **Stop words** | Common English words (`the`, `and`, `for`) filtered out before matching so they don't inflate scores. |
| **Intent** | The classification result: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools can help), or `ACTION_MISSING` (no tool exists). |
| **ROUTER_URL** | The HTTP endpoint (OpenAI-compatible) for the lightweight 3B model used by triage and capability gate. |
| **Context window**

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:50 PM EST.*
