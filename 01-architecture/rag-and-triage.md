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

**Pass 1 — Explicit directives.** The user can override routing with `@`-prefixed tags:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Pass 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ok`) map to CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model on `agx-orin`.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate(prompt)` function returns a dict with four keys: `intent`, `matched_tools`, `mutating`, and `missing_capability`.

**Intent classification** follows three states:

- **REASONING** — Purely conceptual questions needing no live cluster data, repo scan, or file lookup.
- **ACTION_AVAILABLE** — The request requires live data *and* a matching tool exists in the registry.
- **ACTION_MISSING** — The user commands an action no registered tool can perform.

**Tool matching** uses a multi-stage algorithm:

1. **Create-tool detection.** Cues like `"make a tool"`, `"build a tool"`, or `"new tool"` trigger `create_tool` if it exists in the registry. Confirmation follow-ups (`"yes"`, `"go ahead"`, `"proceed"`) are also caught when the previous assistant message offered tool creation.
2. **Exact name match.** Any prompt word matching a registered tool name via word-boundary regex is captured.
3. **Stem scoring.** Remaining registry tools are scored by matching 5-character stems against tool names and descriptions. The top 6 scored candidates are appended.
4. **Core grounding tools.** A fixed set — `read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output` — is always injected to ensure the model can ground its answers.

**Mutation flagging** checks matched tools against `MUTATING_TOOLS` (imported from `harness_policy`). If any matched tool is mutating, the `mutating` flag is set to `True`, which downstream logic uses to require explicit user confirmation before execution.

### LLM-Based Gate Prompt

A secondary path uses a structured LLM prompt (`GATE_PROMPT`) that asks the 3B model to classify the prompt into strict JSON with the same four fields. This provides a fallback or parallel evaluation path for ambiguous prompts.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token limit, preventing context overflow during multi-turn sessions.

### Tool Registry

The `REGISTRY` (imported from `tools/`) is the authoritative map of all available tools. Each entry contains a `name` and `desc` (description). The registry is consumed by both the capability gate and the runner for dispatch.

---

## 3. Deployment & Wiring

### File Structure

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
    ├── __init__.py    # REGISTRY export
    ├── sync_rag.py
    └── _wiki_planner.py
```

### Wiki Planner Watch Paths

The `_wiki_planner.py` module defines file-watch lists for automated wiki regeneration. Key watched files include `capability_gate.py`, `router_triage.py`, `history_budget.py`, `runner.py`, and `sync_rag.py`. When any of these change, dependent wiki pages (e.g., `tools/03-tool-registry.md`) are flagged for rebuild.

### Configuration

- **`ROUTER_URL`** is defined in `config.py` and points to the OpenAI-compatible endpoint of the 3B model instance.
- **`MUTATING_TOOLS`** is defined in `harness_policy.py` and contains the set of tool names that modify cluster state (e.g., deploy, restart, delete operations).

### RAG Sync

`sync_rag.py` indexes homelab documentation into Qdrant. The wiki planner references it as both a watched file and a pipeline dependency, ensuring the vector store stays current with repo changes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **Tier-0** | The first processing stage; the initial triage layer before any heavy model is invoked. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **REGISTRY** | The Python dict mapping tool names to metadata (description, etc.); the single source of truth for available tools. |
| **MUTATING_TOOLS** | A set of tool names that perform write/modify operations; triggers a confirmation gate before execution. |
| **ROUTER_URL** | The HTTP endpoint (OpenAI-compatible) for the lightweight 3B routing model. |
| **Intent** | The capability gate's classification of what the user wants: pure reasoning, an available action, or a missing capability. |
| **Stem scoring** | A fuzzy matching technique that truncates words to 5 characters and scores overlap against tool names/descriptions. |
| **Core grounding tools** | A fixed set of tools always injected into matched results so the model can always read files, search, and query inventory. |
| **Tier (CHAT/CODE/STRATEGY)** | Three routing tiers: CHAT for casual conversation, CODE for coding tasks, STRATEGY for complex grounded reasoning

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:24 PM EST.*
