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

The `classify_tier(prompt)` function uses a two-pass strategy:

**Explicit model overrides** — Users can force a tier by prefixing their message with a handle:

| Handle | Tier |
|--------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Heuristic fallback** — Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) map to CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect (agx-orin).

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function accepts the current prompt plus optional previous assistant/user turns. It returns a dict with four fields:

- **`intent`** — `REASONING`, `ACTION_AVAILABLE`, or `ACTION_MISSING`
- **`matched_tools`** — list of tool names from the registry
- **`mutating`** — boolean flag if any matched tool is in `MUTATING_TOOLS`
- **`missing_capability`** — short phrase describing an unfulfillable request

The matching logic operates in three phases:

1. **Create-tool detection** — Cues like `"make a tool"`, `"scaffold a tool"`, or confirmation phrases (`"yes"`, `"go ahead"`, `"proceed"`) after a prior offer trigger `create_tool` with `mutating: True`.
2. **Confirmation replay** — If the previous assistant turn offered a mutating action (`"Ready to execute this task. Please confirm"`), a confirmation word replays the original gate evaluation and forces `mutating: True`.
3. **Stem-based fuzzy scoring** — Tool names and descriptions are stemmed (first 5 chars for words ≥6 chars), stop words are removed, and each registry entry is scored by stem overlap. The top 6 non-matched tools are appended.

Finally, **core grounding tools** are always injected:

```
read_inventory, read_file, repo_map, grep_repo,
rag_search, wiki_search, find_tool,
search_output, read_output
```

This guarantees the model can always access live cluster state, files, repos, wiki, and memory regardless of prompt phrasing.

### history_budget.py — Context Window Management

This module trims conversation history to stay within the model's token limit, preventing context overflow during multi-turn sessions.

### Tool Registry (`tools/`)

The `REGISTRY` dict (imported from `tools/__init__.py`) maps tool names to metadata including descriptions. The `MUTATING_TOOLS` set (from `harness_policy.py`) identifies tools that change system state, enabling the gate to flag destructive operations for confirmation.

---

## 3. Deployment & Wiring

### File Layout

```
lab-runner/
├── router_triage.py
├── capability_gate.py
├── history_budget.py
├── runner.py
├── web.py
├── config.py          # ROUTER_URL definition
├── harness_policy.py  # MUTATING_TOOLS
└── tools/
    ├── __init__.py    # REGISTRY
    ├── sync_rag.py
    └── _wiki_planner.py
```

### Watched Files for Wiki Sync

The `_wiki_planner.py` module defines file watchers that trigger RAG re-indexing when core modules change:

| Watched Files | Wiki Slug |
|---------------|-----------|
| `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py` | (core pipeline page) |
| `tools/` directory | `tools/03-tool-registry.md` |

### Configuration

The `ROUTER_URL` in `config.py` points to the OpenAI-compatible endpoint serving `qwen2.5-3b-instruct`. Both triage and gate modules import this single URL, keeping the routing layer lightweight and co-located.

### RAG Pipeline

`sync_rag.py` indexes homelab documentation into **Qdrant** (vector DB). The `rag_search` tool queries this index at inference time, providing grounded answers from canonical sources rather than relying solely on model weights.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU resources from large ones. |
| **Tier-0** | The first processing stage; lightweight routing/triage before heavy inference. |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with retrieved documents from a vector store. |
| **Qdrant** | An open-source vector database used to store and query embeddings for RAG. |
| **REGISTRY** | A Python dict mapping tool names to metadata (description, handler). The single source of truth for available tools. |
| **MUTATING_TOOLS** | A set of tool names that modify system state (e.g., write files, run commands). The gate flags these for user confirmation. |
| **CORE_GROUNDING_TOOLS** | Tools always injected into `matched_tools` so the model can always read live data regardless of prompt content. |
| **Stem matching** | A fuzzy text-matching technique: truncate words to their first 5 characters, then score overlap between prompt stems and tool descriptions. |
| **Stop words** | Common English words (`the`, `and`, `for`, etc.) excluded from matching to reduce noise. |
| **Intent classification** | Determining whether a prompt needs pure reasoning (`REASONING`), a tool call (`ACTION_AVAILABLE`), or something impossible (`ACTION_MISSING`). |
| **OpenAI-compatible endpoint** | An API server exposing `/chat/completions` and `/models` routes, allowing any OpenAI SDK client to query it. |
| **Tier (CHAT/CODE/STRATEGY)** | Routing tiers: CHAT = casual conversation, CODE = coding tasks, STRATEGY = complex grounded reasoning with tool access. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:11 PM EST.*
