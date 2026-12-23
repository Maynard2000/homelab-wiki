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

The `classify_tier(prompt)` function uses a two-pass strategy:

**Pass 1 — Explicit directives.** The user can override routing with `@`-prefixed tags:

| Tag(s) | Tier |
|--------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Pass 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) resolve to CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model on `agx-orin`.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate(prompt, prev_assistant, prev_user)` function returns a dict with four keys:

- **`intent`** — one of `REASONING`, `ACTION_AVAILABLE`, or `ACTION_MISSING`.
- **`matched_tools`** — list of tool names from `REGISTRY` relevant to the prompt.
- **`mutating`** — `True` if any matched tool is in `MUTATING_TOOLS` (from `harness_policy`).
- **`missing_capability`** — a short phrase describing what's needed when no tool can fulfill the request.

The matching logic proceeds in stages:

1. **Create-tool detection.** If the user says "make a tool", "build a tool", etc., or confirms a prior offer (`"via create_tool if you confirm"`), the gate immediately returns `ACTION_AVAILABLE` with `create_tool` matched and `mutating: True`.
2. **Confirmation replay.** If the previous assistant offered a mutating action (`"ready to execute this task. please confirm"`) and the user replies with a confirmation cue (`yes`, `go ahead`, `proceed`, `do it`), the gate re-evaluates the *previous user prompt* and marks the result as mutating.
3. **Exact name match.** Any tool name appearing verbatim in the prompt (word-boundary regex) is added to `matched`.
4. **Stem-based fuzzy scoring.** Remaining tools are scored by comparing 5-character stems of prompt words against tool names and descriptions. Stop words (`the`, `and`, `for`, …) are excluded. The top 6 non-mutating candidates are appended.
5. **Core grounding injection.** A fixed set of **CORE_GROUNDING_TOOLS** is always appended if present in the registry:

```
read_inventory, read_file, repo_map, grep_repo,
rag_search, wiki_search, find_tool,
search_output, read_output
```

This guarantees the model always has access to inventory, file, repo, wiki, and [RAG](/06-learning/how-rag-works) search capabilities regardless of prompt content.

### history_budget.py — Context Window Management

`history_budget.py` trims conversation history to stay within the model's token limit. It is watched alongside the core pipeline files and participates in the wiki-planner's file set.

### Tool Registry

The `REGISTRY` (imported from `tools/`) is the single source of truth for all available tools. Each entry carries a `desc` field used by the stem-scoring algorithm. The wiki-planner references a `_tool_table()` helper to generate a complete tool listing for documentation sync.

---

## 3. Deployment & Wiring

### File Watch Set

The wiki-planner (`_wiki_planner.py`) monitors these files for changes and triggers documentation sync:

| Watch Group | Files |
|-------------|-------|
| Core pipeline | `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py` |
| Tool registry | `tools/` (directory) |

### Wiki Page Sync

The planner maps wiki slugs to source files and RAG queries. For example, `tools/03-tool-registry.md` pulls context from `router_triage.py` and injects the full tool table via `_tool_table()`. The `runbooks/04-operations-and-roadmap.md` page references operational runbooks and future roadmap content.

### Configuration

- **`ROUTER_URL`** — imported from `config.py`; points to the OpenAI-compatible endpoint serving the 3B routing model.
- **`MUTATING_TOOLS`** — imported from `harness_policy`; defines which tools require confirmation before execution.
- **`REGISTRY`** — imported from `tools/`; the canonical tool manifest.

### RAG Pipeline

`sync_rag.py` indexes homelab documentation, wiki pages, and repo files into **Qdrant** (vector database). The `rag_search` tool queries this index at inference time, providing grounded answers. It is included in `CORE_GROUNDING_TOOLS`, ensuring it is always available.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **Tier-0** | The first processing stage; lightweight routing/triage before heavier models engage. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **Qdrant** | An open-source vector database used to store and query embeddings for RAG. |
| **REGISTRY** | The Python dict (in `tools/`) listing every tool lab-runner can invoke, with descriptions. |
| **MUTATING_TOOLS** | A set defined in `harness_policy` marking tools that change state (write, delete, deploy) and require user confirmation. |
| **CORE_GROUNDING_TOOLS** | A fixed tuple of tools always injected into the matched set — inventory, file, repo, wiki, and RAG search — so the model never lacks grounding context. |
| **Intent** | The capability gate's classification: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools matched), or `ACTION_MISSING` (no tool can fulfill the request). |
| **Stem scoring** |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:53 PM EST.*
