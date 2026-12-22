# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **Capability [Gate](/glossary#gate)** subsystem is the [Tier-0](/glossary#tier-0) intelligence layer of **lab-runner**. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

**Phase 1 — Explicit directives.** User-supplied model tags override all heuristics:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Phase 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) resolve to CHAT. All other substantive requests default to **STRATEGY**, ensuring every non-trivial prompt reaches the AI Architect (agx-orin) for grounded reasoning and tool accuracy.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function accepts the current prompt plus optional prior assistant/user turns. It returns a dict with four fields: `intent`, `matched_tools`, `mutating`, and `missing_capability`.

**[Intent](/glossary#intent) classification** follows three categories:

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — Any request to scan, audit, check, verify, inspect, read, or list live cluster state, inventory, files, repos, wiki, memory, web, or past chat history where a tool in the registry matches.
- **ACTION_MISSING** — User explicitly commands an external action or hardware control that no tool in the registry can perform.

**Tool matching** uses a multi-stage algorithm:

1. **Explicit name match** — Any tool name appearing verbatim in the prompt is matched via word-boundary regex.
2. **[Stem scoring](/glossary#stem-scoring)** — Remaining registry tools are scored by comparing 5-character stems of prompt words against tool names and descriptions. Top-scoring candidates (up to 6) are appended.
3. **Core grounding injection** — A fixed set of `CORE_GROUNDING_TOOLS` (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) is always injected if present in the registry, guaranteeing baseline observability.

**Mutation detection** checks matched tools against `MUTATING_TOOLS` (imported from `harness_policy`). If any matched tool is mutating, the `mutating` flag is set to `True`, triggering a confirmation gate before execution.

**Confirmation flow** — When the previous assistant turn offered a mutating action (`"Ready to execute this task. Please confirm"`), the gate re-evaluates the prior user prompt and returns `ACTION_AVAILABLE` with `mutating: True` on confirmation cues (`yes`, `confirm`, `go ahead`, `do it`, `proceed`, `stage it`).

### Tool Registry

The `REGISTRY` dict (from `tools/__init__.py`) maps tool names to metadata including a `desc` field used for stem scoring. The registry is the single source of truth for what lab-runner can do.

### history_budget.py — Context Window Management

`history_budget.py` trims conversation history to fit within the model's token limit, preventing context overflow during multi-turn sessions.

---

## 3. Deployment & Wiring

### File Layout

All core modules live under the lab-runner directory:

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context budget |
| `runner.py` | Prompt dispatch |
| `web.py` | Web interface |
| `tools/sync_rag.py` | RAG index sync |
| `harness_policy.py` | Mutating tool policy |

### Watched Files for Wiki Sync

The wiki planner (`_wiki_planner.py`) monitors these files for changes and triggers documentation regeneration:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- `tools/` directory (for registry changes)

### Configuration

The `ROUTER_URL` is imported from `config.py` and points to the OpenAI-compatible endpoint serving the 3B triage model. Both triage and capability gate calls use `/chat/completions` against this URL.

### RAG Pipeline

`sync_rag.py` indexes homelab documentation, wiki pages, and repo files into **Qdrant** (vector database). The `rag_search` tool queries this index at runtime, providing grounded answers from canonical sources.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping a small model resident so large models can be loaded/unloaded without contention. |
| **Tier-0** | The first processing layer; here, the lightweight routing/triage stage before any heavy model runs. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt for grounded answers. |
| **Qdrant** | An open-source vector database used to store and query document embeddings for RAG. |
| **REGISTRY** | The Python dict mapping tool names to metadata; the authoritative list of all tools lab-runner can invoke. |
| **MUTATING_TOOLS** | A set of tools that modify state (write files, run commands); triggers a confirmation gate before execution. |
| **CORE_GROUNDING_TOOLS** | A fixed tuple of read-only tools always injected into matched sets to ensure baseline file/repo/wiki access. |
| **Intent** | The classification result: REASONING (no tools needed), ACTION_AVAILABLE (tools matched), or ACTION_MISSING (no tool can fulfill). |
| **Stem scoring** | A lightweight fuzzy-match technique: truncate words to 5 characters and score overlap against tool names/descriptions. |
| **ROUTER_URL** | The OpenAI-compatible API endpoint serving the 3B triage model, shared by both `router_triage.py` and `capability_gate.py`. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:33 PM EST.*
