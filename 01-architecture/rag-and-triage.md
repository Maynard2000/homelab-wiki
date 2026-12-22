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

**Pass 1 — Explicit directives.** Users can override routing with `@`-prefixed tags:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Pass 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) resolve to CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model on `agx-orin`.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function returns a structured dict with four fields:

- **`intent`** — One of `REASONING`, `ACTION_AVAILABLE`, or `ACTION_MISSING`.
- **`matched_tools`** — List of tool names from the registry relevant to the prompt.
- **`mutating`** — Boolean flag; `True` if any matched tool is in `MUTATING_TOOLS`.
- **`missing_capability`** — Short phrase describing an unsupported action, or `None`.

The matching logic operates in three stages:

1. **Create-tool detection.** If the prompt contains cues like `"make a tool"` or `"build a tool"`, or if the previous assistant message offered `create_tool` and the user confirms (`"yes"`, `"go ahead"`, `"proceed"`), the gate immediately returns `ACTION_AVAILABLE` with `create_tool` matched and `mutating: True`.

2. **Confirmation replay.** If the assistant previously offered a mutating action (`"Ready to execute this task. Please confirm"`) and the user confirms, the gate re-evaluates the *previous user prompt* to recover the original tool match, then marks the result as mutating.

3. **Stem-based fuzzy matching.** The function tokenizes the prompt, strips stop words, and builds 5-character stems. Each tool in `REGISTRY` is scored by how many stems appear in its name or description. The top six scored tools are appended to the match list. Finally, all **core grounding tools** are force-included:

```
read_inventory, read_file, repo_map, grep_repo,
rag_search, wiki_search, find_tool,
search_output, read_output
```

This guarantees the model always has access to filesystem, inventory, and knowledge-base lookups regardless of prompt phrasing.

### Tool Registry & Mutating Tools

The `REGISTRY` (imported from `tools/__init__.py`) is a dictionary mapping tool names to metadata including a `desc` field. The `MUTATING_TOOLS` set (from `harness_policy.py`) lists tools that modify state — these trigger the `mutating` flag and require user confirmation before execution.

### history_budget.py — Context Window Management

`history_budget.py` trims conversation history to fit within the model's token limit, preventing context overflow during multi-turn sessions.

---

## 3. Deployment & Wiring

### File Watch & Hot-Reload

The `_wiki_planner.py` module defines a file-watching configuration for the runner. The following files are monitored for changes and trigger a reload:

| Watched File | Role |
|-------------|------|
| `capability_gate.py` | Intent classification |
| `router_triage.py` | Tier routing |
| `history_budget.py` | Context trimming |
| `web.py` | Web interface |
| `runner.py` | Main dispatch loop |
| `sync_rag.py` | RAG index sync |
| `tools/` (directory) | All tool definitions |

### Wiki Page Sync

The planner also manages wiki page generation. Each page entry specifies a `slug`, `title`, `rag_query` for retrieval context, a list of source `files`, and `watch` paths. For example, the Tool Registry page (`tools/03-tool-registry.md`) watches the entire `tools/` directory and injects a live tool table via `_tool_table()`.

### Configuration

The `ROUTER_URL` is imported from `config.py` and points to the OpenAI-compatible endpoint serving the 3B routing model. No additional environment variables are required for the gate subsystem itself — all tool definitions live in the `tools/` package and are discovered at import time via `REGISTRY`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping the routing model in its own small memory footprint so larger models aren't displaced. |
| **Tier-0** | The first processing stage; the initial triage layer that classifies and routes before any heavy model runs. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt so the model answers from real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **REGISTRY** | A Python dictionary mapping tool names to metadata (description, etc.). The capability gate queries it to find which tools can handle a request. |
| **MUTATING_TOOLS** | A set of tool names that perform write/modify operations. The gate flags these so the system can require user confirmation before execution. |
| **Core Grounding Tools** | A fixed set of tools (`read_inventory`, `rag_search`, `wiki_search`, etc.) always included in the match list so the model can always look up live data. |
| **Stem matching** | A lightweight fuzzy-match technique: words are truncated to 5 characters and compared against tool names/descriptions to find relevance without requiring exact keyword matches. |
| **Intent** | The classification result from the capability gate — `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools can help), or `ACTION_MISSING` (no tool exists for the request). |
| **ROUTER_URL** | The OpenAI-compatible API endpoint for the small 3B model used by both

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:42 AM EST.*
