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

The `classify_tier(prompt)` function uses a deterministic, rule-based approach — no LLM call is needed for triage:

- **Explicit model tags** in the prompt (`@router`, `@3b`, `@14b`, `@tactician`, `@32b`, `@strategist`, `@architect`, `@think`) force a specific tier.
- **Trivial greetings** (`hi`, `hello`, `thanks`, `ping`, `ok`) resolve to `CHAT`.
- **All substantive requests default to `STRATEGY`**, routing to the AI Architect model on `agx-orin` for grounded reasoning and tool accuracy.

This conservative default ensures no complex request accidentally lands on a small model.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function performs three jobs:

1. **Create-tool detection** — Cues like `"make a tool"`, `"build a tool"`, or confirmation phrases (`"yes"`, `"go ahead"`, `"proceed"`) after a prior offer trigger `create_tool` with `mutating: True`.
2. **Confirmation replay** — If the previous assistant message offered a mutating action (`"Ready to execute this task. Please confirm"`), a confirmation reply re-evaluates the original prompt and marks the result as mutating.
3. **Stem-based tool scoring** — For all other prompts, the function tokenizes the input, strips stop words, and scores every tool in `REGISTRY` by matching word stems against tool names and descriptions. The top 6 scored tools are appended to any exact-name matches.

**Core grounding tools** (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) are always injected into `matched_tools`, guaranteeing the model can access live cluster state and documentation.

The return dict contains:

| Field | Type | Meaning |
|-------|------|---------|
| `intent` | string | `ACTION_AVAILABLE` or `REASONING` |
| `matched_tools` | list | Tool names to expose |
| `mutating` | bool | Any matched tool is in `MUTATING_TOOLS` |
| `missing_capability` | string/null | What the user asked for that no tool can do |

### Tool Registry

The `REGISTRY` (imported from `tools/__init__.py`) is a dictionary mapping tool names to metadata including a `desc` field used for stem matching. The `MUTATING_TOOLS` set (from `harness_policy.py`) identifies tools that change cluster state — these are flagged so the runner can require explicit user confirmation before execution.

### history_budget.py

Manages the conversation context window. It trims or summarizes prior turns to keep the total token count within the model's limit, preventing truncation of the system prompt or tool definitions.

---

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a watch list for the RAG sync pipeline. Key watched files include:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

When any of these files change, the corresponding wiki page is regenerated and re-indexed into Qdrant. The planner also generates pages for the **Tool Registry** (`tools/03-tool-registry.md`) and **Operational Runbooks** (`runbooks/04-operations-and-roadmap.md`), pulling in the live tool table via `_tool_table()`.

### Configuration

The `ROUTER_URL` is imported from `config.py` and points to the OpenAI-compatible endpoint serving the 3B triage model. The capability gate uses this URL for its LLM-based fallback classification prompt (`GATE_PROMPT`), which requests strict JSON output with `intent`, `matched_tools`, `mutating`, and `missing_capability` fields.

### Import Chain

```
config.py          → ROUTER_URL
tools/__init__.py  → REGISTRY
harness_policy.py  → MUTATING_TOOLS
capability_gate.py → evaluate_capability_gate()
router_triage.py   → classify_tier()
runner.py          → orchestrates both, dispatches to model
```

The runner calls `classify_tier()` first to select the model, then `evaluate_capability_gate()` to build the tool manifest passed to the LLM's function-calling interface.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. Isolating models across GPUs prevents OOM errors. |
| **Tier-0** | The first processing layer; lightweight routing/triage before heavy inference. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers. |
| **Qdrant** | The vector database used to store and search document embeddings for RAG. |
| **REGISTRY** | A Python dict mapping tool names to metadata; the single source of truth for available tools. |
| **MUTATING_TOOLS** | A set of tool names that modify cluster state; triggers confirmation gates. |
| **Stem matching** | Truncating words to their first 5 characters to fuzzy-match against tool descriptions without requiring exact keywords. |
| **Core grounding tools** | A fixed set of tools always injected into the matched list so the model can always read live data. |
| **ROUTER_URL** | The OpenAI-compatible API endpoint for the lightweight triage model. |
| **Intent** | Classification of a prompt as `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools matched), or `ACTION_MISSING` (no tool can fulfill the request). |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:52 AM EST.*
