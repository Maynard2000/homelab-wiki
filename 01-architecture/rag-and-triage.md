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

The `classify_tier(prompt)` function uses a two-pass strategy:

**Pass 1 — Explicit model tags.** The user can override routing by embedding a tag in the prompt:

| Tag(s) | Tier |
|--------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Pass 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) are classified as CHAT. All other substantive requests default to **STRATEGY**, ensuring every non-trivial prompt reaches the AI Architect model on `agx-orin` for grounded reasoning and tool accuracy.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function returns a dict with four keys: `intent`, `matched_tools`, `mutating`, and `missing_capability`. It operates in three phases:

**Phase 1 — Create-tool detection.** If the user says "make a tool", "build a tool", "scaffold a tool", etc., or confirms a prior offer (`"yes"`, `"confirm"`, `"go ahead"`), the gate immediately returns `ACTION_AVAILABLE` with `create_tool` as the matched tool and `mutating: True`.

**Phase 2 — Confirmation replay.** If the previous assistant message contained `"ready to execute this task. please confirm"` and the user replies with a confirmation cue, the gate re-evaluates the *previous user prompt* to recover the original tool match, then returns `mutating: True`.

**Phase 3 — Registry matching.** The function scans the full `REGISTRY` for exact word-boundary matches against the prompt. It then applies a **stem-scoring algorithm**: words of 3+ characters (excluding a stop-word list) are stemmed to their first 5 characters, and each registry tool's name + description is scored. The top 6 scored tools are appended. Finally, all `CORE_GROUNDING_TOOLS` are force-included:

- `read_inventory`, `read_file`, `repo_map`, `grep_repo`
- `rag_search`, `wiki_search`, `find_tool`
- `search_output`, `read_output`

The `mutating` flag is set to `True` if any matched tool appears in `MUTATING_TOOLS` (imported from `harness_policy`).

### LLM-Based Gate Prompt

A secondary LLM path (`GATE_PROMPT`) sends the prompt plus `CANDIDATE_TOOLS` to the router model, requesting strict JSON output:

```json
{"intent":"REASONING"|"ACTION_AVAILABLE"|"ACTION_MISSING",
 "matched_tools":["name"],"mutating":bool,
 "missing_capability":"short phrase or null"}
```

Rules enforced by the prompt:
- **REASONING** — purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — any request to scan, audit, check, inspect, read, or list live state where a tool matches.
- **ACTION_MISSING** — user commands an external action no tool can perform.

### history_budget.py — Context Management

This module trims conversation history to stay within the model's token window. It is watched alongside the other core files for live-reload during development.

---

## 3. Deployment & Wiring

### File Watch & Live Reload

The `_wiki_planner.py` configuration defines a watch list for the core pipeline files:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

Changes to any of these trigger a reload, enabling rapid iteration without restarting the full stack.

### Wiki Page Generation

The planner maps wiki slugs to source files and RAG queries. For example, the **Tool Registry** page (`tools/03-tool-registry.md`) pulls context from `router_triage.py` and injects a live tool table via `_tool_table()`. It watches the entire `tools/` directory.

### Imports & Dependencies

| Module | Imports From |
|--------|-------------|
| `capability_gate.py` | `config.ROUTER_URL`, `tools.REGISTRY`, `harness_policy.MUTATING_TOOLS` |
| `router_triage.py` | Standalone (no external imports shown) |
| `_wiki_planner.py` | `RUNNER_DIR` paths, `_tool_table()` |

The `ROUTER_URL` from `config` points to the OpenAI-compatible endpoint serving the 3B model. The `REGISTRY` dict from `tools` maps tool names to metadata (including `desc` fields used in stem scoring).

### Port & Service Notes

The router model is served via the shared `ROUTER_URL` endpoint. Both triage and capability gate hit the same `/chat/completions` path, so only one model instance needs to be running. The RAG pipeline (`sync_rag.py`) writes to **Qdrant**, which must be available for `rag_search` and `wiki_search` tool calls to function.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **Tier-0** | The first processing layer; here, the lightweight routing/triage stage before any heavy model runs. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt for grounded answers. |
| **Qdrant** | An open-source vector database used to store and query document embeddings for the RAG pipeline. |
| **REGISTRY** | A Python dict mapping every available tool name to its metadata (description, type, etc.). |
| **MUTATING_TOOLS** | A set of tool names that modify state (write, delete, restart). The gate flags these so the system can require confirmation. |
| **CORE_GROUNDING_TOOLS** | A tuple of tools always included in matched results — they provide read-only access to inventory, files, repos, wiki, and search output.

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:38 AM EST.*
