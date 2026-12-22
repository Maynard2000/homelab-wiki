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

**Pass 1 — Explicit directives.** The user can override routing with `@`-prefixed tags:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Pass 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) map to CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model.

### capability_gate.py — Intent & Tool Matching

`evaluate_capability_gate(prompt, prev_assistant, prev_user)` returns a dict with four keys: `intent`, `matched_tools`, `mutating`, and `missing_capability`.

**[Intent](/glossary#intent) classification** follows three states:

- **REASONING** — Purely conceptual questions needing no live cluster data, file reads, or wiki lookups.
- **ACTION_AVAILABLE** — The request requires inspecting live state (inventory, repos, files, memory, web) *and* a matching tool exists in the registry.
- **ACTION_MISSING** — The user commands an action no registered tool can perform.

**Tool matching** uses a multi-layer strategy:

1. **Explicit name match** — Regex word-boundary search of tool names against the prompt.
2. **Stem-based fuzzy scoring** — Words ≥3 chars (minus a stop-word list) are stemmed to 5 characters and scored against each tool's name and description. Top 6 candidates are appended.
3. **Core grounding tools** — A fixed set (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) is always injected to guarantee grounding capability.

**Mutation detection** checks matched tools against `MUTATING_TOOLS` (imported from `harness_policy`). If any matched tool is mutating, the gate flags `mutating: True`, triggering a confirmation flow.

**Confirmation flow** — The gate tracks conversational state via `prev_assistant` and `prev_user`. If the assistant previously offered a mutating action ("Ready to execute this task. Please confirm") or a tool creation ("via `create_tool` if you confirm"), and the user replies with a confirmation cue (`yes`, `confirm`, `go ahead`, `do it`, `proceed`, etc.), the gate re-evaluates the original prompt and returns `ACTION_AVAILABLE` with `mutating: True`.

### Tool Registry

The `REGISTRY` dict (imported from `tools/`) maps tool names to metadata including descriptions. Tools are watched by the wiki planner for documentation sync. The registry is the single source of truth for what lab-runner can do.

### history_budget.py

Manages context window allocation to stay within model token limits. It is watched alongside the core pipeline files for live reload.

---

## 3. Deployment & Wiring

### File Watch List

The wiki planner (`_wiki_planner.py`) monitors these files for changes and triggers documentation regeneration:

| Watch Group | Files |
|-------------|-------|
| Core pipeline | `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py` |
| Tool registry | `tools/` (directory) |

### Wiki Sync Slugs

The planner maintains documentation pages keyed by slug:

| Slug | Title | RAG Query |
|------|-------|-----------|
| `tools/03-tool-registry.md` | Raphael Tool Registry | SSH, Ansible, Docker, wiki |
| `runbooks/04-operations-and-roadmap.md` | Operational Runbooks & Future Roadmap | — |

### Configuration Dependencies

- **`config.py`** — Exports `ROUTER_URL` (OpenAI-compatible endpoint for the 3B model).
- **`harness_policy.py`** — Exports `MUTATING_TOOLS` (set of tool names that modify state).
- **`tools/__init__.py`** — Exports `REGISTRY` (dict of all available tools and metadata).

### RAG Pipeline

`sync_rag.py` indexes homelab documentation into **Qdrant** (vector database). The `rag_search` tool queries this index at inference time, providing grounded answers from wiki pages, repo files, and operational docs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The first processing layer; lightweight routing/triage before heavier models engage. |
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with retrieved documents from a vector store. |
| **Qdrant** | An open-source vector database used to store and query document embeddings. |
| **REGISTRY** | The Python dict mapping tool names to metadata; the canonical list of all available tools. |
| **MUTATING_TOOLS** | A set of tool names that perform write/modify operations (as opposed to read-only). |
| **CORE_GROUNDING_TOOLS** | A fixed tuple of tools always injected into matched results to ensure the model can ground its answers in real data. |
| **Intent** | The capability gate's classification of what the user wants: pure reasoning, an available action, or a missing capability. |
| **Stem** | A truncated word form (first 5 chars) used for fuzzy matching tool names against prompt text. |
| **Stop words** | Common English words filtered out before fuzzy matching to reduce noise. |
| **OpenAI-compatible** | An API endpoint that mimics the OpenAI `/chat/completions` interface, allowing any conforming model server to be used interchangeably. |
| **Wiki planner** | A background process (`_wiki_planner.py`) that watches source files and regenerates documentation pages when they change. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:19 AM EST.*
