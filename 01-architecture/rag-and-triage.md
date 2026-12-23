# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **[Capability Gate](/06-learning/how-rag-works)** subsystem is the [Tier-0](/glossary#tier-0) intelligence layer of **lab-runner**. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

The `classify_tier(prompt)` function uses a two-pass strategy:

**Pass 1 — Explicit model overrides.** Users can force a tier by prefixing their prompt with a model tag:

| Tag(s) | Tier |
|--------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Pass 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) are classified as CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model.

### `capability_gate.py` — Intent & Tool Matching

The `evaluate_capability_gate()` function returns a structured dict with four fields:

- **`intent`** — one of `REASONING`, `ACTION_AVAILABLE`, or `ACTION_MISSING`
- **`matched_tools`** — list of tool names from the registry
- **`mutating`** — boolean flag if any matched tool is in `MUTATING_TOOLS`
- **`missing_capability`** — short phrase describing an unfulfillable request, or `None`

The matching logic proceeds in three stages:

1. **Create-tool detection.** If the prompt contains cues like `"make a tool"`, `"build a tool"`, or `"new tool"`, and `create_tool` exists in the registry, it is matched immediately with `mutating: True`. Confirmation follow-ups (`"yes"`, `"go ahead"`, `"proceed"`) are also caught by checking the previous assistant message for `"via create_tool if you confirm"`.

2. **Stem-based fuzzy matching.** The prompt is tokenized, stop words are removed, and remaining words are stemmed to 5 characters. Each tool's name and description are scored against these stems (exact name match = 3 pts, description match = 2 pts). The top 6 scored tools are appended.

3. **Core grounding tools.** A fixed set of tools — `read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output` — are always injected into `matched_tools` if they exist in the registry. This guarantees the model can always ground its answers in live data.

The `MUTATING_TOOLS` set (imported from `harness_policy`) is checked to set the `mutating` flag, which downstream logic uses to require explicit user confirmation before executing destructive operations.

### `history_budget.py` — Context Window Management

This module trims conversation history to stay within the model's token limit, preventing context overflow during multi-turn sessions.

### `runner.py` — Dispatch

The runner receives the triage tier and capability gate result, then routes the prompt to the appropriate model endpoint with the correct tool set attached.

---

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines file-watch groups for automated wiki regeneration. The core pipeline watches:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

When any watched file changes, the corresponding wiki page is regenerated via RAG queries. The tool registry page (`tools/03-tool-registry.md`) watches the entire `tools/` directory and injects a live `_tool_table()` into the generated documentation.

### Key Imports & Dependencies

| Module | Imports From | Role |
|--------|-------------|------|
| `capability_gate.py` | `tools.REGISTRY`, `harness_policy.MUTATING_TOOLS` | Tool matching |
| `router_triage.py` | `config.ROUTER_URL` | Model endpoint |
| `capability_gate.py` | `urllib.request` | LLM API calls |

The `ROUTER_URL` is configured in `config.py` and points to the OpenAI-compatible endpoint serving the 3B triage model. The `REGISTRY` dict in `tools/__init__.py` maps tool names to metadata including descriptions used for fuzzy matching.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + matched_tools + mutating flag)
  → history_budget.py (trim context)
  → runner.py (dispatch to model + tools)
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **Tier-0** | The first processing layer; lightweight routing/triage before heavy inference. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **REGISTRY** | A Python dict mapping tool names to metadata (description, handler). Central catalog of all available tools. |
| **MUTATING_TOOLS** | A set of tool names that perform write/destroy operations; triggers a confirmation gate before execution. |
| **CORE_GROUNDING_TOOLS** | A fixed tuple of tools always injected into matched results so the model can always access live inventory, files, repos, and wiki. |
| **Stem matching** | Truncating words to 5 characters to catch variations (e.g., `"audit"` matches `"auditing"`). |
| **Stop words** | Common English words (`the`, `and`, `for`) filtered out before matching to reduce noise. |
| **Intent** | The capability gate's classification: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools matched), or `ACTION_MISSING` (no tool can fulfill the request). |
| **`ROUTER_URL`** | The OpenAI-compatible API endpoint for the lightweight triage model, configured in `config.py`. |
| **`_wiki_planner.py`** | A module

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:30 PM EST.*
