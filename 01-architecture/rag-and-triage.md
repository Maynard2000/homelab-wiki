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

**Explicit model overrides** — Users can force a tier via `@`-mentions:

| Mention | Tier |
|---------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Automatic classification** — Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) map to CHAT. All other substantive requests default to **STRATEGY**, routing to the AI Architect model on `agx-orin` for grounded reasoning and tool accuracy.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function returns a dict with four keys: `intent`, `matched_tools`, `mutating`, and `missing_capability`.

**[Intent](/glossary#intent) classification** follows three states:

- **REASONING** — Purely conceptual questions needing no live cluster data, repo scan, or file lookup.
- **ACTION_AVAILABLE** — Any request to scan, audit, check, verify, inspect, read, or list live state where a tool in `CANDIDATE_TOOLS` matches.
- **ACTION_MISSING** — User commands an external action no tool can perform.

**Tool matching** uses a multi-stage algorithm:

1. **Create-tool detection** — Cues like `"make a tool"`, `"build a tool"`, `"scaffold a tool"` trigger `create_tool` directly.
2. **Confirmation flow** — If the previous assistant message offered a mutating action (`"Ready to execute this task. Please confirm"`), a user reply of `"yes"`, `"confirm"`, `"go ahead"`, etc. re-evaluates the prior prompt and marks the result as `mutating: True`.
3. **Exact name match** — Regex word-boundary search of every tool name in `REGISTRY` against the prompt.
4. **Stem-based fuzzy scoring** — Remaining tools are scored by matching 5-character stems against tool names and descriptions. Stop words (`the`, `and`, `for`, `with`, etc.) are filtered out. Top 6 candidates are appended.
5. **Core grounding tools** — A fixed set (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) is always injected to ensure the model can ground its answers.

**Mutating flag** — Set to `True` if any matched tool appears in `MUTATING_TOOLS` (imported from `harness_policy`). This triggers a confirmation gate before execution.

### history_budget.py — Context Window Management

Manages conversation history length to stay within model token limits, trimming older messages when the context grows too large.

### Tool Registry (`tools/`)

The `REGISTRY` dict (imported from `tools/__init__.py`) maps tool names to metadata including descriptions. The `_wiki_planner.py` module watches `tools/` for changes and generates wiki documentation via RAG queries.

---

## 3. Deployment & Wiring

### File Watch & Sync

The `_wiki_planner.py` configuration defines a watch list for the core pipeline files:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

Changes to any of these trigger wiki regeneration. The tool registry wiki page (`tools/03-tool-registry.md`) watches the entire `tools/` directory and pulls context from `router_triage.py`.

### Key Imports & Dependencies

| Module | Imports From | Role |
|--------|-------------|------|
| `capability_gate.py` | `config`, `tools`, `harness_policy` | Gate logic |
| `router_triage.py` | `config` (ROUTER_URL) | Tier routing |
| `runner.py` | All above | Dispatch |

### Configuration

The `ROUTER_URL` is defined in `config.py` and points to the OpenAI-compatible endpoint serving the 3B triage model. The `MUTATING_TOOLS` set in `harness_policy.py` defines which tools require user confirmation before execution.

### RAG Pipeline

`sync_rag.py` indexes homelab documentation into Qdrant. The wiki planner generates RAG queries per page slug (e.g., `"Raphael tools registry capabilities SSH Ansible Docker wiki"`) to keep documentation searchable and grounded.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM prompts with relevant documents fetched from a vector store. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **Tier-0** | The first processing stage — lightweight routing/triage before heavier models engage. |
| **REGISTRY** | A Python dict mapping tool names to metadata (description, category). Central catalog of all available tools. |
| **MUTATING_TOOLS** | A set of tool names that modify state (write, delete, deploy). These require explicit user confirmation. |
| **ROUTER_URL** | The HTTP endpoint (OpenAI-compatible) for the lightweight 3B triage model. |
| **Intent** | The Capability Gate's classification of what the user wants: REASONING, ACTION_AVAILABLE, or ACTION_MISSING. |
| **Stem matching** | Truncating words to 5 characters for fuzzy matching — e.g., `"inventory"` → `"inven"` matches `"read_inventory"`. |
| **Core grounding tools** | A fixed set of tools always injected into matched results to ensure the model can access live data. |
| **Confirmation flow** | A two-step safety pattern: the assistant proposes a mutating action, then waits for explicit user approval before executing. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:05 AM EST.*
