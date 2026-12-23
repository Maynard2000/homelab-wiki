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

**Pass 1 — Explicit directives.** User-supplied model tags override all heuristics:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Pass 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) map to CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model on `agx-orin`.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function returns a dict with four keys: `intent`, `matched_tools`, `mutating`, and `missing_capability`. It operates in three phases:

**Phase 1 — Tool creation & confirmation shortcuts.** If the user says "create a tool" (or similar cues) and `create_tool` exists in the registry, the gate immediately returns `ACTION_AVAILABLE` with `mutating: True`. It also handles multi-turn confirmation: if the previous assistant message offered to execute a task and the user replies "yes" or "confirm", the gate re-evaluates the original prompt and marks the result as mutating.

**Phase 2 — Stem-based fuzzy matching.** The function tokenizes the prompt, strips stop words (`the`, `and`, `for`, …), and creates 5-character stems for words ≥ 6 chars. Each tool in `REGISTRY` is scored by checking whether its stems appear in the tool's name or description. The top 6 non-matching tools are appended.

**Phase 3 — Core grounding injection.** A fixed set of `CORE_GROUNDING_TOOLS` is always appended to the matched list, ensuring the model can always access essential data sources:

- `read_inventory`, `read_file`, `repo_map`, `grep_repo`
- `rag_search`, `wiki_search`, `find_tool`
- `search_output`, `read_output`

The `mutating` flag is set to `True` if any matched tool appears in `MUTATING_TOOLS` (imported from `harness_policy`).

### history_budget.py — Context Window Management

This module trims conversation history to stay within the model's token limit, preventing context overflow during multi-turn sessions.

### Tool Registry

The `REGISTRY` dict (from `tools/__init__.py`) maps tool names to metadata including a `desc` field used for fuzzy matching. The registry is the single source of truth for all available capabilities — SSH, Ansible, Docker, wiki operations, file reads, and more.

---

## 3. Deployment & Wiring

### File Watch & Hot-Reload

The `_wiki_planner.py` module defines a watch list for the RAG sync pipeline. When any of these files change, the wiki planner triggers a re-index:

| Watched File | Role |
|--------------|------|
| `capability_gate.py` | Intent classification |
| `router_triage.py` | Tier routing |
| `history_budget.py` | Context trimming |
| `web.py` | Web interface |
| `runner.py` | Prompt dispatch |
| `sync_rag.py` | RAG index sync |
| `tools/` (directory) | Tool registry |

### RAG Sync Pipeline

`sync_rag.py` indexes wiki pages, repo files, and documentation into **Qdrant** (vector database). Each wiki page entry in the planner specifies:

- **`slug`** — URL path for the wiki page
- **`rag_query`** — Semantic search query for retrieval
- **`files`** — Source files to index
- **`extra_context`** — Dynamic content injected at sync time (e.g., the full tool table via `_tool_table()`)

### Configuration

The `ROUTER_URL` is imported from `config.py` and points to the OpenAI-compatible endpoint serving the 3B routing model. The `MUTATING_TOOLS` set is imported from `harness_policy`, centralizing the safety policy for destructive operations.

### Integration Flow

```
User Prompt
  → router_triage.classify_tier()     # CHAT / CODE / STRATEGY
  → capability_gate.evaluate()        # intent + tools + mutating flag
  → history_budget.trim()             # fit context window
  → runner.dispatch()                 # send to model + execute tools
```

The gate's JSON output (`intent`, `matched_tools`, `mutating`, `missing_capability`) is consumed by `runner.py` to decide whether to invoke tools, require confirmation, or fall back to pure reasoning.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU used to hold model weights and inference state. |
| **RAG** | Retrieval-Augmented Generation — a technique where the model retrieves relevant documents from a vector store before answering, grounding responses in real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for RAG. |
| **Tier-0** | The first processing stage — lightweight routing/triage before heavier models engage. |
| **3B / 14B / 32B** | Model parameter counts (3 billion, 14 billion, 32 billion). Smaller models are faster but less capable; larger models reason better but need more VRAM. |
| **Intent** | The classified purpose of a user prompt: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools can help), or `ACTION_MISSING` (no tool exists). |
| **Mutating** | A flag indicating a tool will change state (write files, restart services) rather than just read data. |
| **Stem** | A truncated word form (first 5 characters) used for fuzzy matching tool names against prompt keywords. |
| **Stop words** | Common English words (`the`, `and`, `for`) filtered out before matching to reduce noise. |
| **Core

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:01 PM EST.*
