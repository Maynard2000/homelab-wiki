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

The `classify_tier(prompt)` function uses explicit user directives and heuristic fallbacks:

- **Explicit overrides**: User-supplied tags like `@router`, `@3b` force CHAT; `@14b`, `@7b`, `@tactician` force CODE; `@32b`, `@35b`, `@strategist`, `@architect`, `@think` force STRATEGY.
- **Trivial chat detection**: Greetings like "hi", "hello", "thanks", "ping" are short-circuited to CHAT.
- **Default fallback**: All substantive requests default to **STRATEGY**, routed to the AI Architect (agx-orin) for grounded reasoning and tool accuracy.

This design means the system is conservative — it assumes most requests need the most capable model unless explicitly downgraded.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate(prompt, prev_assistant, prev_user)` function returns a structured dict with four fields:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `ACTION_AVAILABLE` | Tool match found |
| `matched_tools` | list of tool names | Candidate tools for execution |
| `mutating` | bool | Any matched tool is destructive |
| `missing_capability` | string or None | Gap description |

The gate uses a **three-pass matching strategy**:

1. **Explicit tool creation cues** — Phrases like "create a tool", "build a tool", "new tool" trigger `create_tool` directly. Confirmation follow-ups ("yes", "go ahead", "do it") are detected via `prev_assistant` context.
2. **Word-boundary regex match** — Tool names appearing verbatim in the prompt are matched first.
3. **Stem-based fuzzy scoring** — Remaining registry tools are scored by matching 5-character stems against tool names and descriptions. [Stop words](/glossary#stop-words) ("the", "and", "for") are excluded. Top 6 candidates are appended.

Finally, **CORE_GROUNDING_TOOLS** (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) are always injected to ensure grounding data is available regardless of prompt phrasing.

### Mutating Tool Detection

The `MUTATING_TOOLS` set (imported from `harness_policy`) identifies tools that perform write operations. If any matched tool appears in this set, `mutating` is set to `True`, which triggers a confirmation gate before execution — the runner will ask the user to confirm before destructive actions proceed.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token limit, ensuring the system prompt, tool results, and user message all fit without truncation.

---

## 3. Deployment & Wiring

### File Layout

All components live under the `lab-runner/` directory:

```
lab-runner/
├── router_triage.py
├── capability_gate.py
├── history_budget.py
├── runner.py
├── web.py
├── config.py          # ROUTER_URL definition
├── harness_policy.py  # MUTATING_TOOLS set
└── tools/
    ├── __init__.py    # REGISTRY dict
    ├── sync_rag.py
    └── _wiki_planner.py
```

### Watch & Reload Configuration

The `_wiki_planner.py` module defines a file-watch list for live reloading:

- **Watched files**: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- **Tool registry watch**: The entire `tools/` directory is monitored for registry changes.

This enables hot-reload during development — editing any pipeline component triggers a restart without manual intervention.

### RAG Pipeline Integration

`sync_rag.py` indexes homelab documentation into Qdrant. The wiki planner references specific RAG queries for documentation pages (e.g., "3-tier asymmetric inference", "Raphael tools registry capabilities SSH Ansible Docker wiki"), ensuring the vector store stays aligned with current architecture.

### Configuration Dependencies

- **`config.py`** exports `ROUTER_URL` — the OpenAI-compatible endpoint for the 3B routing model.
- **`tools/__init__.py`** exports `REGISTRY` — the master dictionary of all available tools with their metadata and descriptions.
- **`harness_policy.py`** exports `MUTATING_TOOLS` — the set of tool names that require user confirmation before execution.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory used to load model weights |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating an answer |
| **Tier-0** | The first processing layer; lightweight routing before heavier models engage |
| **REGISTRY** | The Python dict mapping tool names to metadata (description, handler) |
| **MUTATING_TOOLS** | Set of tools that modify state (write, delete, deploy) — require confirmation |
| **CORE_GROUNDING_TOOLS** | Tools always injected to ensure answers are grounded in real data |
| **ROUTER_URL** | The HTTP endpoint for the lightweight 3B model used for triage/gating |
| **Stem matching** | Truncating words to 5 characters for fuzzy matching without full NLP |
| **Hot-reload** | Automatically restarting a service when watched files change on disk |
| **Qdrant** | A vector database used to store and search document embeddings |
| **Intent** | Classification of what the user wants: reasoning, action, or impossible |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:57 AM EST.*
