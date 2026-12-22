# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the [Tier-0](/glossary#tier-0) intelligence layer of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

The `classify_tier(prompt)` function uses a deterministic, rule-based approach — no LLM call is needed. It inspects the prompt for explicit model-override tags and trivial-chat patterns:

| Trigger | Tier |
|---------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |
| Trivial greetings (`hi`, `ok`, `thanks`) | CHAT |
| Everything else (default) | STRATEGY |

The default-to-STRATEGY policy ensures all substantive requests reach the AI Architect (agx-orin) for grounded reasoning and tool accuracy.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function returns a dict with four keys: `intent`, `matched_tools`, `mutating`, and `missing_capability`. Its logic proceeds in three phases:

**Phase 1 — Tool-creation shortcuts.** If the prompt contains creation cues (`"make a tool"`, `"new tool"`, etc.) and `create_tool` exists in the registry, the gate immediately returns `ACTION_AVAILABLE` with `mutating: True`. It also handles confirmation flows: if the previous assistant message offered a mutation (`"Ready to execute this task. Please confirm"`), a follow-up `"yes"` re-evaluates the original prompt and marks it mutating.

**Phase 2 — Stem-based tool scoring.** The function tokenizes the prompt, removes stop words, and generates 5-character stems. Each tool in `REGISTRY` is scored by how many stems appear in its name or description. The top six scoring tools are appended to the matched list.

**Phase 3 — Core grounding injection.** A fixed set of `CORE_GROUNDING_TOOLS` — `read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output` — are always appended if present in the registry. This guarantees the downstream model always has access to grounded data sources.

The `MUTATING_TOOLS` set (imported from `harness_policy`) is checked last: if any matched tool is mutating, the `mutating` flag is set to `True`, which triggers a confirmation gate before execution.

### history_budget.py — Context Window Management

`history_budget.py` trims conversation history to fit within the model's token limit, preventing context overflow. It is watched alongside the core pipeline files for hot-reload during development.

### Tool Registry

The `REGISTRY` dict (imported from `tools/`) maps tool names to metadata including descriptions. The `_wiki_planner.py` module watches `tools/` for changes and can regenerate the tool table for documentation. The registry is the single source of truth for what capabilities are available at runtime.

---

## 3. Deployment & Wiring

### File Watch & Hot-Reload

The `_wiki_planner.py` configuration defines a watch list for the core pipeline:

```
"watch": ["capability_gate.py", "router_triage.py",
          "history_budget.py", "web.py", "runner.py",
          "sync_rag.py"]
```

Changes to any of these files trigger a wiki regeneration pass, keeping documentation in sync with code.

### Key Imports & Dependencies

| Module | Imports From | Role |
|--------|-------------|------|
| `capability_gate.py` | `config`, `tools`, `harness_policy` | Gate logic |
| `router_triage.py` | (stdlib only) | Tier classification |
| `runner.py` | All above + `web.py` | Dispatch |

The `ROUTER_URL` is defined in `config.py` and points to the OpenAI-compatible endpoint serving the 3B model. The `REGISTRY` is imported from the `tools` package, and `MUTATING_TOOLS` comes from `harness_policy`.

### RAG Pipeline

`sync_rag.py` populates a Qdrant vector store with wiki pages, repo files, and documentation. The `rag_search` tool (always included via `CORE_GROUNDING_TOOLS`) queries this index at runtime, enabling grounded answers without hallucination.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping a small model resident so large models can load/unload without contention. |
| **RAG** | Retrieval-Augmented Generation — a technique where the model retrieves relevant documents from a vector store before answering, grounding its response in real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **REGISTRY** | A Python dict mapping tool names to metadata (description, etc.). It is the authoritative list of all tools the system can invoke. |
| **MUTATING_TOOLS** | A set of tool names that perform write/modify operations (as opposed to read-only). The gate flags these so a confirmation step can be enforced. |
| **CORE_GROUNDING_TOOLS** | A fixed tuple of read-only tools (`read_inventory`, `rag_search`, `wiki_search`, etc.) that are always injected into the matched tool list, ensuring the model can always access grounded data. |
| **Intent** | The classification result from the capability gate: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools matched), or `ACTION_MISSING` (user wants something no tool can do). |
| **Tier** | A routing category: CHAT (lightweight), CODE (medium reasoning), or STRATEGY (deep reasoning). Determined by `router_triage.py`. |
| **Stem** | A truncated word fragment (first 5 characters for words ≥ 6 chars). Used in fuzzy tool matching to tolerate partial keyword overlap. |
| **Stop words** | Common English words (`the`, `and`, `for`, etc.) filtered out before scoring to reduce noise in tool matching. |
| **ROUTER_URL** | The base URL of the OpenAI-compatible API endpoint serving the small routing model. Defined in `config.py`.

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:52 AM EST.*
