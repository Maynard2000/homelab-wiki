# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the Tier-0 intelligence layer of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

The `classify_tier(prompt)` function uses a deterministic, rule-based approach — no LLM call is needed for routing:

- **Explicit model overrides**: User prefixes like `@router`, `@3b` force CHAT; `@14b`, `@7b`, `@tactician` force CODE; `@32b`, `@35b`, `@strategist`, `@architect`, `@think` force STRATEGY.
- **Trivial chat detection**: Greetings like "hi", "hello", "thanks", "ping" are short-circuited to CHAT.
- **Default fallback**: All substantive requests default to **STRATEGY**, routed to the AI Architect (agx-orin) for grounded reasoning and tool accuracy.

### capability_gate.py — Intent & Tool Matching

`evaluate_capability_gate(prompt, prev_assistant, prev_user)` returns a structured dict with four fields: `intent`, `matched_tools`, `mutating`, and `missing_capability`.

**Intent classification** follows three states:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Conceptual/math/coding — no live data needed |
| `ACTION_AVAILABLE` | Live cluster/file/wiki action with a matching tool |
| `ACTION_MISSING` | User wants an action no tool can perform |

**Tool matching** uses a multi-stage strategy:

1. **Explicit name match** — regex word-boundary search of prompt against all `REGISTRY` tool names.
2. **Stem-based fuzzy scoring** — tokens ≥3 chars (minus stopwords) are stemmed to 5 chars and scored against tool name + description. Top 6 non-mutating candidates are appended.
3. **Core grounding tools** — `read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output` are always injected if present in the registry.

**Mutation detection** checks matched tools against `MUTATING_TOOLS` (imported from `harness_policy`). The gate also handles **confirmation flows**: if the previous assistant message offered a mutating action or a `create_tool` scaffold, and the user replies with a confirmation cue ("yes", "confirm", "go ahead", "proceed"), the gate re-evaluates the original prompt and marks the result as `mutating: True`.

### history_budget.py — Context Window Management

Manages conversation history length to stay within the model's token limit, trimming older messages when needed.

### Tool Registry (`tools/`)

The `REGISTRY` dict (imported from `tools`) maps tool names to metadata including descriptions. Tools are watched by the wiki planner for documentation sync. The registry is the single source of truth for what lab-runner can do.

---

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` configuration defines which files trigger documentation regeneration:

| Wiki Slug | Watched Files |
|-----------|---------------|
| Core pipeline | `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py` |
| Tool registry | `tools/` directory |

When any watched file changes, the planner regenerates the corresponding wiki page and syncs it to the RAG index via `sync_rag.py` → Qdrant.

### Configuration

- **`ROUTER_URL`** — imported from `config`; points to the OpenAI-compatible endpoint for the 3B routing model.
- **`REGISTRY`** — imported from `tools`; the canonical tool manifest.
- **`MUTATING_TOOLS`** — imported from `harness_policy`; a set of tool names that modify state (e.g., `create_tool`).

### Pipeline Flow

```
User Prompt
  → router_triage.classify_tier()     # CHAT / CODE / STRATEGY
  → capability_gate.evaluate_capability_gate()  # intent + tools
  → history_budget (trim context)
  → runner.py (dispatch to model + tools)
```

The gate runs **before** model dispatch, ensuring the correct tools are loaded and the right model tier receives the prompt. Mutating tools require explicit user confirmation before execution.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping a small model loaded for routing so large models aren't wasted on triage. |
| **Tier-0** | The first processing layer; the initial gate that classifies and routes before any heavy model runs. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store (Qdrant) and injecting them into the prompt for grounded answers. |
| **REGISTRY** | The Python dict mapping tool names to metadata; the authoritative list of all capabilities lab-runner exposes. |
| **MUTATING_TOOLS** | A set of tool names that change system state (write files, create scaffolds). These require user confirmation before execution. |
| **CORE_GROUNDING_TOOLS** | A tuple of tools always injected into `matched_tools` (e.g., `rag_search`, `read_file`) to ensure the model can always ground its answers in real data. |
| **Intent** | The capability gate's classification of what the user wants: pure reasoning, an available action, or a missing capability. |
| **ROUTER_URL** | The HTTP endpoint (OpenAI-compatible) for the lightweight 3B model used by both triage and the capability gate. |
| **Stem-based scoring** | A fuzzy matching technique: tokens are truncated to 5 characters and scored against tool descriptions to find approximate matches when exact names aren't mentioned. |
| **Confirmation flow** | A two-step safety pattern: the assistant proposes a mutating action, then waits for the user to confirm before executing. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:10 AM EST.*
