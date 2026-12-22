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

The `classify_tier(prompt)` function uses a deterministic, rule-based approach — no LLM call required:

- **Explicit model tags** in the prompt (`@router`, `@3b` → CHAT; `@14b`, `@7b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@architect`, `@think` → STRATEGY) override all heuristics.
- **Trivial greetings** (`hi`, `hello`, `thanks`, `ping`, `ok`) are short-circuited to CHAT.
- **Default fallback**: all substantive requests route to **STRATEGY** (the AI Architect on `agx-orin`), ensuring grounded reasoning and tool accuracy by default.

This means the system errs on the side of sending work to the most capable model unless the user explicitly opts for a lighter tier.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function returns a structured dict with four fields:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `ACTION_AVAILABLE` | A tool can handle this |
| `matched_tools` | list of tool names | Candidates from REGISTRY |
| `mutating` | bool | Any matched tool writes state |
| `missing_capability` | string or None | What's unavailable |

The matching logic operates in three passes:

1. **Explicit tool creation** — If the user says "create a tool" / "build a tool" (or confirms a prior offer), `create_tool` is matched immediately with `mutating: True`.
2. **Confirmation replay** — If the previous assistant message offered a mutating action and the user confirms (`yes`, `go ahead`, `proceed`), the gate re-evaluates the original prompt and marks it mutating.
3. **Stem-based fuzzy matching** — For all other prompts, tool names and descriptions are scored against stemmed keywords from the user's message (stop words removed, words ≥3 chars, stems truncated to 5 chars). The top 6 scored tools are appended.

Finally, **`CORE_GROUNDING_TOOLS`** are always injected to guarantee the model can ground its answers:

```
read_inventory, read_file, repo_map, grep_repo,
rag_search, wiki_search, find_tool,
search_output, read_output
```

The `MUTATING_TOOLS` set (imported from `harness_policy`) is checked to set the `mutating` flag — this triggers confirmation prompts before any state-changing operation executes.

### Tool Registry

The `REGISTRY` (imported from `tools/__init__.py`) is the single source of truth for all available tools. Each entry maps a tool name to metadata including a `desc` field used in stem matching. The registry is watched by the wiki planner (`_wiki_planner.py`) which auto-generates documentation pages like `tools/03-tool-registry.md`.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the context window of the target model. `runner.py` is the final dispatcher — it receives the tier, intent, and matched tools, then routes the prompt to the appropriate model endpoint or executes tool calls.

---

## 3. Deployment & Wiring

### File Watch & Sync

The `_wiki_planner.py` configuration defines which files trigger wiki regeneration:

| Watched Files | Triggers |
|---------------|----------|
| `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py` | Core pipeline docs |
| `tools/` directory | Tool registry page |

### Key Imports & Dependencies

- `config.ROUTER_URL` — the OpenAI-compatible endpoint for the 3B triage model.
- `tools.REGISTRY` — tool name → metadata mapping.
- `harness_policy.MUTATING_TOOLS` — set of tool names that mutate state.

### Routing Flow Summary

```
User Prompt
  → router_triage.classify_tier()     # CHAT / CODE / STRATEGY
  → capability_gate.evaluate()        # intent + matched_tools
  → history_budget (trim context)
  → runner.py (dispatch to model/tools)
```

The gate is **synchronous and deterministic** — no LLM call is needed for triage or tool matching in the current implementation. The `GATE_PROMPT` constant in `capability_gate.py` defines the JSON schema for LLM-based classification (used as a fallback or in extended configurations), but the primary path uses regex and stem matching for speed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping a small model resident so larger models can load/unload without contention. |
| **Tier-0** | The first processing layer; the triage/gate layer that runs before any heavy model. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store (Qdrant) to ground LLM answers in real data. |
| **REGISTRY** | The Python dict mapping tool names to metadata; the authoritative list of all callable tools. |
| **MUTATING_TOOLS** | A set of tool names that change system state (write files, run commands); triggers a confirmation prompt before execution. |
| **CORE_GROUNDING_TOOLS** | Tools always injected into the matched set so the model can always read files, search the wiki, or query inventory. |
| **Stem matching** | A lightweight fuzzy-match technique: truncate words to 5 characters and check if they appear in tool names/descriptions. Avoids needing embeddings for fast routing. |
| **ROUTER_URL** | The HTTP endpoint (OpenAI-compatible) serving the small 3B triage model. |
| **Intent** | The classification result: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools can help), or `ACTION_MISSING` (no tool exists for this). |
| **Qdrant** | The vector database used for RAG indexing of homelab documentation and wiki pages. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:30 AM EST.*
