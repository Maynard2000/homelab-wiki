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

The `classify_tier(prompt)` function uses a two-phase strategy:

**Phase 1 — Explicit directives.** The user can override routing with `@`-prefixed tags:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Phase 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ok`) map to CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model on `agx-orin`.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function returns a structured dict with four fields:

- **`intent`** — `REASONING`, `ACTION_AVAILABLE`, or `ACTION_MISSING`
- **`matched_tools`** — list of tool names from the registry
- **`mutating`** — boolean flag if any matched tool is in `MUTATING_TOOLS`
- **`missing_capability`** — short phrase describing an unsupported action

The matching logic operates in three stages:

1. **Create-tool detection.** Cues like `"create a tool"`, `"build a tool"`, or confirmation phrases (`"yes"`, `"go ahead"`) after a prior offer trigger `create_tool` directly.
2. **Confirmation replay.** If the previous assistant message offered a mutating action (`"Ready to execute this task. Please confirm"`), the gate re-evaluates the *previous user prompt* to recover the original tool match, then marks the result as `mutating: True`.
3. **Stem-based scoring.** For all remaining registry tools, the function tokenizes the prompt, strips stop words, truncates words to 5-character stems, and scores each tool by matching stems against its name and description. The top 6 scored tools are appended.

**Core grounding tools** (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) are always injected into `matched_tools` if they exist in the registry, guaranteeing the model can always access live cluster state.

### Tool Registry

The `REGISTRY` dict (imported from `tools/`) maps tool names to metadata including a `desc` field used for stem scoring. The `MUTATING_TOOLS` set (from `harness_policy`) identifies tools that modify state — the gate flags these so the runner can require explicit user confirmation before execution.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token limit, preventing context overflow during multi-turn sessions. It is watched alongside the core pipeline files for live-reload during development.

---

## 3. Deployment & Wiring

### File Layout

All core modules live under `lab-runner/`:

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

### Watched Files for Wiki Sync

The `_wiki_planner.py` module defines a watch list for automatic wiki regeneration. The Capability Gate page watches:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

Changes to any of these trigger a wiki rebuild for the affected slug.

### RAG Pipeline

`sync_rag.py` indexes repo files and wiki pages into **Qdrant**. The `rag_search` tool queries this index at inference time, providing grounded answers from homelab documentation without requiring the model to hallucinate infrastructure details.

### Configuration

The `ROUTER_URL` in `config.py` points to the OpenAI-compatible endpoint serving the 3B triage model. Both `router_triage.py` and `capability_gate.py` import this single URL, keeping the routing layer lightweight and stateless.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **Tier-0** | The first processing layer; triage/routing before any heavy model runs. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground model output in real data. |
| **Qdrant** | An open-source vector database used to store and query embeddings for RAG. |
| **REGISTRY** | A Python dict mapping tool names to metadata (description, etc.) used by the capability gate for matching. |
| **MUTATING_TOOLS** | A set of tool names that change system state; the gate flags these to require user confirmation. |
| **CORE_GROUNDING_TOOLS** | Tools always injected into matched results so the model can always read live cluster state. |
| **Stem scoring** | A lightweight text-matching technique: truncate words to 5 chars, score tools by how many stems appear in their name/description. |
| **Intent** | The classification result: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools matched), or `ACTION_MISSING` (no tool can fulfill the request). |
| **ROUTER_URL** | The OpenAI-compatible API endpoint for the lightweight 3B model used by both triage and capability gate. |
| **Slug** | A URL-friendly identifier for a wiki page, used by `_wiki_planner.py` to map source files to documentation. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:56 PM EST.*
