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

The `classify_tier(prompt)` function uses explicit user overrides and keyword heuristics:

- **Explicit overrides**: `@router`, `@3b` → CHAT; `@14b`, `@7b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@architect`, `@think` → STRATEGY.
- **Trivial chat detection**: Greetings like "hi", "hello", "thanks", "ping" are classified as CHAT.
- **Default**: All substantive requests default to **STRATEGY**, routed to the AI Architect (agx-orin) for grounded reasoning and tool accuracy.

### `capability_gate.py` — Intent & Tool Matching

The `evaluate_capability_gate(prompt, prev_assistant, prev_user)` function performs multi-stage matching:

1. **Tool-creation detection**: Checks for cues like "make a tool", "create a tool", "scaffold a tool" or confirmation of a previously offered `create_tool` action.
2. **Mutation confirmation**: If the previous assistant message offered a mutating action ("Ready to execute this task. Please confirm"), and the user replies with a confirmation cue ("yes", "go ahead", "proceed"), the gate re-evaluates the original prompt and flags `mutating: True`.
3. **Exact name matching**: Scans the prompt for any tool name from `REGISTRY` using word-boundary regex.
4. **Stem-based fuzzy scoring**: For unmatched tools, it extracts meaningful stems (5-char prefixes of words ≥6 chars), scores each tool by stem overlap with its name and description, and appends the top 6 candidates.
5. **Core grounding tools**: Always appends `CORE_GROUNDING_TOOLS` — `read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output` — ensuring the model always has access to read-only context-gathering tools.

The return dict contains:

```python
{
  "intent": "ACTION_AVAILABLE",
  "matched_tools": ["tool1", "tool2", ...],
  "mutating": False,
  "missing_capability": None
}
```

The `MUTATING_TOOLS` set (imported from `harness_policy`) determines whether any matched tool performs a write/execute operation.

### `history_budget.py` — Context Window Management

Manages conversation history length to stay within the model's token limit, trimming older messages when needed.

### `runner.py` — Dispatch

Receives the triage tier and capability gate result, selects the appropriate model endpoint, and executes the prompt — either as a direct [LLM](/06-learning/how-rag-works) call or with tool-augmented context.

---

## 3. Deployment & Wiring

### File Watch & Reload

The `_wiki_planner.py` configuration defines file watchers for live-reload during development:

| Watch Group | Files |
|-------------|-------|
| Core pipeline | `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py` |
| Tool registry | `tools/` directory |

Changes to any watched file trigger a reload, ensuring the gate and router stay in sync with the latest tool definitions.

### Wiki Sync Integration

The planner maintains wiki pages that are kept in sync via [RAG](/06-learning/how-rag-works) queries. Key pages include:

- `tools/03-tool-registry.md` — Full tool table, sourced from `router_triage.py` and the `tools/` directory.
- `runbooks/04-operations-and-roadmap.md` — Operational runbooks.

Each wiki page definition includes a `rag_query` for vector search grounding, a `files` list for source context, and a `watch` list for change detection.

### Imports & Dependencies

```
capability_gate.py
  ├── config.ROUTER_URL
  ├── tools.REGISTRY
  └── harness_policy.MUTATING_TOOLS
```

The `ROUTER_URL` is configured in `config.py` and points to the OpenAI-compatible endpoint serving the 3B triage model. The `REGISTRY` dict in `tools/` maps tool names to metadata (description, handler function). `harness_policy` centralizes the list of tools that perform mutations, enabling a single source of truth for safety gating.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **Tier-0** | The first processing layer; lightweight routing/triage before any heavy model inference. |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM prompts with relevant documents fetched from a vector store. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for RAG. |
| **REGISTRY** | A Python dict mapping tool names to metadata (description, handler). The single source of truth for available tools. |
| **MUTATING_TOOLS** | A set of tool names that perform write/execute operations (as opposed to read-only). Used to flag safety-sensitive actions. |
| **CORE_GROUNDING_TOOLS** | A tuple of always-available read-only tools (`rag_search`, `read_file`, etc.) injected into every capability gate result. |
| **Intent** | The capability gate's classification: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools matched), or `ACTION_MISSING` (user wants something no tool can do). |
| **Stem matching** | A lightweight fuzzy-match technique: truncate words to 5 characters, score tools by how many stems appear in the tool's name/description. |
| **`ROUTER_URL`** | The OpenAI-compatible API endpoint (`/chat/completions`) for the 3B triage model, shared by both `router_triage.py` and `capability_gate.py`. |
| **`harness_policy`** | A module that centralizes safety policy — specifically which tools are classified as mutating. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:07 PM EST.*
