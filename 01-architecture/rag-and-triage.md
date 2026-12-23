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

### `router_triage.py` — Tier Classification

The `classify_tier(prompt)` function uses explicit user overrides via **at-mentions**, then falls back to heuristic rules:

| At-Mention | Tier | Notes |
|------------|------|-------|
| `@router`, `@3b` | CHAT | Lightweight triage |
| `@14b`, `@7b`, `@tactician` | CODE | Mid-tier reasoning |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY | Deep reasoning |

Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) are short-circuited to **CHAT**. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model on `agx-orin`.

### `capability_gate.py` — Intent & Tool Matching

The `evaluate_capability_gate(prompt, prev_assistant, prev_user)` function returns a structured dict with four fields:

- **`intent`** — One of `REASONING`, `ACTION_AVAILABLE`, or `ACTION_MISSING`.
- **`matched_tools`** — List of tool names from the registry relevant to the prompt.
- **`mutating`** — Boolean flag; `True` if any matched tool is in `MUTATING_TOOLS` (from `harness_policy`).
- **`missing_capability`** — Short phrase describing what's unavailable, or `None`.

**Matching logic proceeds in three passes:**

1. **Explicit name match** — Any tool name appearing verbatim in the prompt (word-boundary regex) is matched immediately.
2. **Stem scoring** — Remaining registry tools are scored by stem overlap (5-character prefixes) against tool name + description. Top 6 non-mutating candidates are appended.
3. **Core grounding injection** — Tools from `CORE_GROUNDING_TOOLS` (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) are always appended if registered, guaranteeing the model can ground its answers.

**Confirmation flow:** If the previous assistant message offered a mutating action (`"ready to execute this task. please confirm"`), and the user replies with a confirmation cue (`yes`, `confirm`, `go ahead`, `do it`, `proceed`, etc.), the gate re-evaluates the *previous* user prompt and returns `ACTION_AVAILABLE` with `mutating: True`. This two-step confirmation prevents accidental mutations.

**Tool creation flow:** If `create_tool` is in the registry and the user says `"make a tool"`, `"build a tool"`, `"scaffold a tool"`, etc. — or confirms a prior offer — the gate matches `create_tool` with `mutating: True`.

### `history_budget.py` — Context Window Management

Manages conversation history to stay within the model's token limit, trimming older messages while preserving recent context.

### `runner.py` — Dispatch

Receives the triage tier and capability gate result, then routes the prompt to the appropriate model endpoint or executes matched tools.

---

## 3. Deployment & Wiring

### File Watch & Reload

The `_wiki_planner.py` configuration defines a **watch list** for live-reload during development:

| Watched Files | Purpose |
|---------------|---------|
| `capability_gate.py`, `router_triage.py` | Routing logic |
| `history_budget.py`, `web.py`, `runner.py` | Core pipeline |
| `tools/sync_rag.py` | RAG index sync |
| `tools/` (directory) | Tool registry changes |

Changes to any watched file trigger a wiki regeneration or service reload, ensuring documentation stays in sync with code.

### Key Imports & Dependencies

- `config.ROUTER_URL` — OpenAI-compatible endpoint for the 3B triage model.
- `tools.REGISTRY` — Dict of all registered tools with metadata (`name`, `desc`).
- `harness_policy.MUTATING_TOOLS` — Set of tool names that perform write/mutate operations.
- `urllib.request` — Used for HTTP calls to the router model endpoint.

### RAG Pipeline Integration

`sync_rag.py` indexes wiki pages, repo files, and documentation into **Qdrant** (vector DB). The `rag_search` tool is always injected into `matched_tools` via `CORE_GROUNDING_TOOLS`, ensuring every substantive prompt can retrieve grounded context before the model reasons.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **Tier-0** | The first processing layer; fast, lightweight routing before heavier models engage. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **REGISTRY** | A Python dict mapping tool names to metadata (description, capabilities). Central catalog of all available tools. |
| **MUTATING_TOOLS** | A set of tool names that perform write or state-changing operations (as opposed to read-only). |
| **CORE_GROUNDING_TOOLS** | A tuple of essential read-only tools always injected into matched results to ensure grounded answers. |
| **Intent** | Classification of a prompt as `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools can help), or `ACTION_MISSING` (no tool can fulfill the request). |
| **Stem scoring** | A fuzzy matching technique using 5-character word prefixes to find relevant tools even when exact names aren't mentioned. |
| **`ROUTER_URL`** | Configuration variable pointing to the OpenAI-compatible API endpoint for the lightweight triage model. |
| **Confirmation flow** | A two-step safety pattern: the assistant proposes a mutating action, then waits for explicit user confirmation before executing. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:19 PM EST.*
