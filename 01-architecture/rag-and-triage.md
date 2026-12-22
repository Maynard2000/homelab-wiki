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

The `classify_tier(prompt)` function uses a two-pass strategy:

**Pass 1 — Explicit directives.** The user can override routing with `@`-prefixed tags:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Pass 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) resolve to CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model on `agx-orin`.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate(prompt)` function returns a dict with four keys: `intent`, `matched_tools`, `mutating`, and `missing_capability`.

**[Intent](/glossary#intent) classification** follows three categories:

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — Any request to scan, audit, check, verify, inspect, read, or list live state where a tool in `CANDIDATE_TOOLS` matches.
- **ACTION_MISSING** — User commands an external action or hardware control that no registered tool can perform.

**Tool matching** uses a multi-stage approach:

1. **Explicit name match** — Regex word-boundary search against all tool names in `REGISTRY`.
2. **[Stem scoring](/glossary#stem-scoring)** — Non-stopword tokens are stemmed (first 5 chars for words ≥6 chars) and scored against tool names and descriptions. Top 6 candidates are appended.
3. **Core grounding injection** — A fixed set of `CORE_GROUNDING_TOOLS` (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) is always injected to guarantee grounding capability.

**Mutation detection** checks matched tools against `MUTATING_TOOLS` (imported from `harness_policy`). If any matched tool is mutating, the `mutating` flag is set to `True`, triggering a confirmation gate before execution.

**Confirmation flow** — When the previous assistant message contains `"ready to execute this task. please confirm"` or `"via create_tool if you confirm"`, the gate recognizes affirmative user replies (`yes`, `confirm`, `go ahead`, `do it`, `proceed`, `stage it`, `please do`) and re-evaluates the original prompt to carry forward the matched tools with `mutating: True`.

### Tool Registry

The `REGISTRY` (imported from `tools/__init__.py`) is a dictionary mapping tool names to metadata dicts containing at minimum a `desc` field. Tools are discovered and loaded from the `tools/` directory. The `MUTATING_TOOLS` set from `harness_policy` identifies tools that modify state (e.g., `create_tool`, SSH write operations, Docker mutations).

### history_budget.py — Context Window Management

`history_budget.py` trims conversation history to fit within the model's token limit, preventing context overflow. It is watched alongside the core pipeline files for live reload.

---

## 3. Deployment & Wiring

### File Layout

All core pipeline files live under `RUNNER_DIR`:

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context budget |
| `runner.py` | Model dispatch |
| `web.py` | Web interface |
| `tools/sync_rag.py` | RAG index sync |

### Watch & Reload

The wiki planner (`_wiki_planner.py`) defines a `watch` list for live-reload triggers:

```
["capability_gate.py", "router_triage.py",
 "history_budget.py", "web.py",
 "runner.py", "sync_rag.py"]
```

Changes to any watched file trigger a reload of the affected wiki page or service. The tool registry page (`tools/03-tool-registry.md`) watches the entire `tools/` directory and injects a live tool table via `_tool_table()`.

### Configuration

The `ROUTER_URL` is imported from `config.py` and points to the OpenAI-compatible endpoint serving the 3B triage model. The `harness_policy` module exports `MUTATING_TOOLS` as a set of tool names requiring user confirmation before execution.

### RAG Pipeline

`sync_rag.py` populates a Qdrant vector store with homelab documentation, wiki pages, and repo files. The `rag_search` tool queries this index at runtime, providing grounded answers. The wiki planner also defines RAG queries for specific pages (e.g., `"3-tier asymmetric inference"` for the architecture overview).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. VRAM isolation means keeping small models on GPU while larger models load only when needed. |
| **Tier-0** | The first processing layer; lightweight routing/triage before heavier models engage. |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with retrieved documents from a vector store. |
| **Qdrant** | An open-source vector database used to store and query embeddings for RAG. |
| **REGISTRY** | The Python dict mapping tool names to metadata; the single source of truth for available tools. |
| **MUTATING_TOOLS** | A set of tool names that modify system state; these require explicit user confirmation before execution. |
| **CORE_GROUNDING_TOOLS** | A fixed tuple of tools always injected into matched results to ensure the model can ground answers in real data. |
| **Intent** | The capability gate's classification of a prompt: REASONING (no tools needed), ACTION_AVAILABLE (tools matched), or ACTION_MISSING (no tool can fulfill). |
| **Stem scoring** | A

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:19 PM EST.*
