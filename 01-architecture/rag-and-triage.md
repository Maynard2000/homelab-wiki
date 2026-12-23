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

The `classify_tier(prompt)` function uses a two-phase strategy:

**Explicit directives** — Users can override routing with `@`-prefixed tags:

| Tag(s) | Tier |
|--------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Heuristic fallback** — Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) map to CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model on `agx-orin`.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function returns a structured dict with four fields:

| Field | Values |
|-------|--------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` |
| `matched_tools` | List of tool names from `REGISTRY` |
| `mutating` | `True` if any matched tool is in `MUTATING_TOOLS` |
| `missing_capability` | Short phrase or `None` |

**Matching logic proceeds in three passes:**

1. **Create-tool detection** — Cues like `"make a tool"`, `"build a tool"`, `"scaffold a tool"` trigger `create_tool` if it exists in the registry. Confirmation follow-ups (`"yes"`, `"go ahead"`, `"proceed"`) are also caught when the previous assistant message offered tool creation.
2. **Keyword & stem scoring** — Each registry tool name and description is tokenized. Words are stemmed to 5 characters, stop words are removed, and tools are scored by stem overlap. The top 6 non-exact matches are appended.
3. **Core grounding injection** — A fixed set of **CORE_GROUNDING_TOOLS** (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) are always appended if present in the registry, guaranteeing the model can always ground its answers.

**Mutation safety** — Any tool listed in `harness_policy.MUTATING_TOOLS` sets `mutating: True`, which downstream logic uses to require explicit user confirmation before execution.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token limit, preventing context overflow during multi-turn sessions.

### runner.py — Dispatch

The final dispatcher selects the target model based on the tier from triage and the intent from the capability gate, then either invokes a tool or sends the prompt to the appropriate [LLM](/06-learning/how-rag-works) endpoint.

---

## 3. Deployment & Wiring

### File Watch & Reload

The `_wiki_planner.py` module defines a file-watch list for live reload during development:

```
"watch": ["capability_gate.py", "router_triage.py",
          "history_budget.py", "web.py", "runner.py",
          "sync_rag.py"]
```

Changes to any of these files trigger a reload of the runner process, ensuring the latest logic is active without manual restarts.

### Key Paths

| File | Role |
|------|------|
| `capability_gate.py` | Intent classification + tool matching |
| `router_triage.py` | Tier routing (CHAT/CODE/STRATEGY) |
| `history_budget.py` | Context window trimming |
| `runner.py` | Model/tool dispatch |
| `tools/sync_rag.py` | RAG index sync to Qdrant |
| `harness_policy.py` | `MUTATING_TOOLS` list |
| `config.py` | `ROUTER_URL` endpoint config |

### RAG Sync

`sync_rag.py` indexes wiki pages, repo files, and documentation into **Qdrant**. The `_wiki_planner.py` module orchestrates which files are indexed per wiki slug, with each entry specifying source files, a RAG query string, and watch paths for incremental updates.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **Tier-0** | The first processing stage; lightweight routing/triage before heavier inference. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **REGISTRY** | A Python dict mapping tool names to metadata (description, handler). The single source of truth for available tools. |
| **MUTATING_TOOLS** | A curated list of tools that modify state (write files, run commands). Triggering one sets `mutating: True` and requires user confirmation. |
| **CORE_GROUNDING_TOOLS** | A fixed set of read-only tools always injected into `matched_tools` so the model can always reference live data. |
| **Intent** | The capability gate's classification: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools matched), or `ACTION_MISSING` (no tool can fulfill the request). |
| **ROUTER_URL** | The OpenAI-compatible API endpoint for the lightweight 3B routing model, configured in `config.py`. |
| **Stem scoring** | A lightweight matching technique: words are truncated to 5 characters and scored by overlap against tool names/descriptions to find relevant tools without embeddings. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:39 PM EST.*
