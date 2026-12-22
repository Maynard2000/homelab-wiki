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

The `classify_tier(prompt)` function uses a two-stage approach:

**Stage 1 — Explicit directives.** The user can override routing with `@`-prefixed tokens:

| Directive | Tier |
|-----------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Stage 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ok`) map to CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model on `agx-orin`.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function returns a dict with four fields:

| Field | Values |
|-------|--------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` |
| `matched_tools` | List of tool names from `REGISTRY` |
| `mutating` | `True` if any matched tool is in `MUTATING_TOOLS` |
| `missing_capability` | Short phrase or `None` |

**Matching logic** proceeds in priority order:

1. **Create-tool fast path.** If the user says "make a tool", "build a tool", etc., or confirms a prior offer (`"via create_tool if you confirm"`), the gate immediately returns `ACTION_AVAILABLE` with `create_tool` matched and `mutating: True`.
2. **Mutation confirmation.** If the previous assistant message contained `"ready to execute this task. please confirm"` and the user replies with a confirmation cue (`yes`, `go ahead`, `proceed`, etc.), the gate re-evaluates the *previous* user prompt and returns the original matched tools with `mutating: True`.
3. **Exact name match.** Any tool name appearing verbatim in the prompt (word-boundary regex) is added to `matched`.
4. **[Stem scoring](/glossary#stem-scoring).** Remaining registry tools are scored by stem overlap against their name and description. Stop words are filtered; stems are the first 5 characters of words ≥ 6 chars. The top 6 scored tools are appended.
5. **Core grounding tools.** `CORE_GROUNDING_TOOLS` — `read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output` — are always injected if present in the registry, guaranteeing the model can ground answers in live data.

The `GATE_PROMPT` (used when the LLM-based gate is active) instructs the 3B model to classify into strict JSON with the same four fields, applying rules that distinguish purely conceptual questions (`REASONING`) from requests needing live cluster data (`ACTION_AVAILABLE`) or hardware control no tool can perform (`ACTION_MISSING`).

### Tool Registry

The `REGISTRY` dict (imported from `tools/__init__.py`) maps tool names to metadata including a `desc` field. The `MUTATING_TOOLS` set (from `harness_policy.py`) lists tools that modify state — these trigger the `mutating` flag and require user confirmation before execution.

### history_budget.py

Manages the conversation context window, trimming older messages to stay within the model's token limit. It is watched alongside the other pipeline files for live-reload during development.

---

## 3. Deployment & Wiring

### File Layout

All core pipeline files live under `lab-runner/`:

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context window management |
| `runner.py` | Model dispatch & tool execution |
| `web.py` | Web interface |
| `tools/sync_rag.py` | RAG index sync to Qdrant |

### Wiki Planner Watch List

The `_wiki_planner.py` module defines a watch list for the wiki generation pipeline. Changes to `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, or `sync_rag.py` trigger regeneration of the corresponding wiki pages. The tool registry page (`tools/03-tool-registry.md`) watches the entire `tools/` directory and injects a live tool table via `_tool_table()`.

### Configuration

The `ROUTER_URL` is imported from `config.py` and points to the OpenAI-compatible endpoint serving the 3B triage model. Both the triage and capability gate components share this single endpoint, avoiding duplicate model loads.

### RAG Pipeline

`sync_rag.py` indexes homelab documentation, wiki pages, and repo files into **Qdrant** (vector database). The `rag_search` tool queries this index at inference time, providing grounded answers. The wiki planner references RAG queries like `"3-tier asymmetric inference"` and `"Raphael tools registry capabilities SSH Ansible Docker wiki"` to pull relevant context during page generation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on GPU while larger models load only when needed. |
| **Tier-0** | The first processing stage; lightweight routing/triage before heavier models engage. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt for grounded answers. |
| **Qdrant** | An open-source vector database used to store and query document embeddings for RAG. |
| **REGISTRY** | The Python dict mapping tool names to metadata (description, etc.) in `tools/__init__.py`. |
| **MUTATING_TOOLS** | A set of tool names that modify system state; these require user confirmation before execution. |
| **CORE_GROUNDING_TOOLS** | A tuple of essential tools (`read_inventory`, `rag_search`, etc.) always injected into matched tools to ensure the model can access live data. |
| **Intent** | The classification result: `

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:10 PM EST.*
