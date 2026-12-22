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

The `classify_tier(prompt)` function uses a deterministic, rule-based approach — no LLM call is needed for routing:

- **Explicit model tags** in the prompt (`@router`, `@3b`, `@14b`, `@32b`, etc.) force a tier.
- **Trivial greetings** ("hi", "thanks", "ping") resolve to `CHAT`.
- **Default**: all substantive requests fall through to `STRATEGY`, ensuring they reach the AI Architect (agx-orin) for grounded reasoning and tool accuracy.

This zero-cost triage means the 3B model is never invoked just to decide *which* model to use — the rule engine handles it instantly.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function performs three jobs:

1. **Create-tool detection** — Cues like "make a tool", "build a tool", or confirmation phrases ("yes", "go ahead") after a prior offer trigger `create_tool` with `mutating: True`.
2. **Confirmation replay** — If the previous assistant message offered a mutating action and the user confirms, the gate re-evaluates the original prompt and marks the result as mutating.
3. **Stem-based tool scoring** — For all other prompts, it extracts meaningful words (≥3 chars, stop-word filtered), stems them to 5 characters, and scores each tool in `REGISTRY` by matching stems against tool name and description. The top 6 scored tools are appended to any exact-name matches.

Finally, **`CORE_GROUNDING_TOOLS`** are always injected:

```
read_inventory, read_file, repo_map, grep_repo,
rag_search, wiki_search, find_tool,
search_output, read_output
```

This guarantees the downstream model always has access to grounded data sources regardless of prompt content.

The return dict follows a strict schema:

```json
{
  "intent": "ACTION_AVAILABLE",
  "matched_tools": ["tool_name", ...],
  "mutating": false,
  "missing_capability": null
}
```

### Tool Registry & Mutating Tools

The `REGISTRY` (imported from `tools/`) is a dictionary of all available tools with metadata including descriptions. `MUTATING_TOOLS` (from `harness_policy`) is a separate set identifying tools that change state — any match in the final tool list flips `mutating` to `True`, which triggers a confirmation gate before execution.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token limit, preventing context overflow on larger models.

---

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a file-watch configuration for automated wiki regeneration. Key watched files:

| Watch Group | Files |
|-------------|-------|
| Core pipeline | `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py` |
| Tool registry | `tools/` directory |

When any watched file changes, the planner triggers a [RAG](/06-learning/how-rag-works) re-index and wiki page regeneration for the affected slug.

### Wiki Page Slugs

The planner maps wiki pages to source files and RAG queries:

- **`tools/03-tool-registry.md`** — Pulls from `router_triage.py`, queries RAG for "Raphael tools registry capabilities SSH Ansible Docker wiki", and injects a live tool table via `_tool_table()`.
- **`runbooks/04-operations-and-roadmap.md`** — Operational runbooks and future roadmap content.

### Configuration Import

The gate imports `ROUTER_URL` from `config.py`, which points to the OpenAI-compatible endpoint serving the 3B triage model. The `REGISTRY` import from `tools/` provides the full tool manifest at startup.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **Tier-0** | The first processing layer; here, the lightweight routing/triage stage before any heavy model runs. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt for grounded answers. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **REGISTRY** | The Python dictionary of all registered tools and their metadata (name, description, handler). |
| **MUTATING_TOOLS** | A set of tool names that perform write/destroy operations; flagged to require user confirmation. |
| **CORE_GROUNDING_TOOLS** | Tools always injected into the matched set so the model can always read live data. |
| **Stem matching** | Truncating words to 5 characters to catch morphological variants (e.g., "inspect" → "inspe" matches "inspection"). |
| **Stop words** | Common English words ("the", "and", "for") filtered out before scoring to avoid false matches. |
| **Intent** | The classification result: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools matched), or `ACTION_MISSING` (no tool can fulfill the request). |
| **Mutating** | A boolean flag indicating the matched tools will change system state, requiring explicit user confirmation before execution. |
| **ROUTER_URL** | The HTTP endpoint (OpenAI-compatible) for the lightweight 3B model used by triage and gate logic. |
| **Slug** | A URL-friendly identifier for a wiki page, used by the planner to map source files to rendered documentation. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:32 AM EST.*
