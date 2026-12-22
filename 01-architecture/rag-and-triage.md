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

The `classify_tier(prompt)` function uses explicit model-mention directives and keyword heuristics:

| Directive | Tier |
|-----------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) are short-circuited to CHAT. **All substantive requests default to STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect (agx-orin).

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function performs deterministic, regex-based matching **without** calling the LLM at runtime. It returns a structured dict:

```python
{"intent": str, "matched_tools": list, "mutating": bool, "missing_capability": str|None}
```

**Matching logic (in priority order):**

1. **`create_tool` detection** — If the user says "make a tool", "build a tool", etc., or confirms a prior offer, `create_tool` is matched immediately.
2. **Confirmation replay** — If the previous assistant message offered a mutating action and the user confirms (`yes`, `go ahead`, `do it`), the gate re-evaluates the original prompt and flags `mutating: True`.
3. **Exact name match** — Any tool name appearing verbatim in the prompt is matched via word-boundary regex.
4. **Stem scoring** — Remaining tools are scored by stem overlap (5-char prefixes) against tool names and descriptions. Top 6 non-matched tools are appended.
5. **Core grounding injection** — `CORE_GROUNDING_TOOLS` are always appended if present in the registry.

### CORE_GROUNDING_TOOLS

These tools are unconditionally included to ensure the model can always ground its answers:

`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`

### MUTATING_TOOLS

Imported from `harness_policy.py`, this set identifies tools that change cluster state. If any matched tool is in `MUTATING_TOOLS`, the gate sets `mutating: True`, triggering a confirmation flow before execution.

### Tool Registry

The `REGISTRY` (imported from `tools/`) is a dictionary mapping tool names to metadata dicts with at least a `desc` key. It is the single source of truth for available capabilities. The wiki planner (`_wiki_planner.py`) watches the `tools/` directory and regenerates the tool registry documentation page on change.

---

## 3. Deployment & Wiring

### File Watch & Hot-Reload

The `_wiki_planner.py` configuration defines a watch list for the Capability Gate subsystem:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

Changes to any of these files trigger regeneration of the corresponding wiki page, keeping documentation in sync with code.

### Key Files

| File | Role |
|------|------|
| `capability_gate.py` | Intent classification & tool matching |
| `router_triage.py` | Tier routing (CHAT/CODE/STRATEGY) |
| `history_budget.py` | Context window management |
| `runner.py` | Prompt dispatch to model/tool |
| `tools/sync_rag.py` | RAG index sync to Qdrant |
| `harness_policy.py` | MUTATING_TOOLS definition |
| `config.py` | `ROUTER_URL` and model endpoints |

### Configuration

- **`ROUTER_URL`** — Defined in `config.py`; points to the OpenAI-compatible endpoint serving the 3B triage model.
- **`REGISTRY`** — Populated by importing `tools/__init__.py`; each tool module registers itself.
- **`MUTATING_TOOLS`** — A frozenset in `harness_policy.py` listing tools that require user confirmation before execution.

### Integration Flow

```
User Prompt
  → router_triage.classify_tier()     # CHAT / CODE / STRATEGY
  → capability_gate.evaluate()        # intent + matched_tools
  → history_budget (trim context)     # stay within token limit
  → runner.py dispatch                # model call or tool execution
```

The gate runs **synchronously** before the model call, ensuring the runner knows exactly which tools to expose and whether confirmation is required.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory used to load model weights. |
| **Tier-0** | The first processing layer; lightweight routing before heavy inference. |
| **RAG** | Retrieval-Augmented Generation — grounding LLM answers in a vector-indexed document store. |
| **Qdrant** | An open-source vector database used to store and query embeddings. |
| **REGISTRY** | The Python dict mapping tool names to metadata; single source of truth for capabilities. |
| **MUTATING_TOOLS** | Tools that modify cluster state; require explicit user confirmation. |
| **CORE_GROUNDING_TOOLS** | Tools always injected into matched set to ensure factual grounding. |
| **Intent** | Classification of a prompt as REASONING, ACTION_AVAILABLE, or ACTION_MISSING. |
| **Stem scoring** | Matching tool relevance by comparing 5-character prefixes of words against tool names/descriptions. |
| **ROUTER_URL** | The OpenAI-compatible API endpoint for the lightweight triage model. |
| **Tier (CHAT/CODE/STRATEGY)** | Routing tiers determining which model size handles the request. |
| **Hot-reload** | Automatically regenerating docs or restarting services when watched files change. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:28 AM EST.*
