# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **Capability [Gate](/glossary#gate)** subsystem is the [Tier-0](/glossary#tier-0) intelligence layer of **lab-runner**. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

### `router_triage.py` — Tier Classification

The `classify_tier(prompt)` function uses explicit user overrides via `@`-mentions:

| Mention | Tier |
|---------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) are auto-classified as CHAT. All other substantive requests default to **STRATEGY**, routing to the AI Architect (agx-orin) for grounded reasoning and tool accuracy.

### `capability_gate.py` — Intent & Tool Matching

The `evaluate_capability_gate(prompt)` function performs deterministic, regex-based tool matching without requiring an LLM call. Its logic proceeds in stages:

1. **Create-tool detection** — Checks for cues like `"make a tool"`, `"build a tool"`, `"scaffold a tool"` or confirmation follow-ups (`"yes"`, `"go ahead"`, `"proceed"`) when the previous assistant message offered `create_tool`.
2. **Mutation confirmation** — If the prior assistant said `"ready to execute this task. please confirm"` and the user confirms, the gate re-evaluates the original prompt and flags `mutating: True`.
3. **Exact name matching** — Scans the prompt for any tool name from `REGISTRY` using word-boundary regex.
4. **Stem-based fuzzy scoring** — For unmatched tools, it extracts meaningful stems (≥3 chars, stop-word filtered), scores each registry entry by stem overlap against its name and description, and appends the top 6 candidates.
5. **Core grounding injection** — Always appends `CORE_GROUNDING_TOOLS` (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) to ensure the model can always ground its answers.

The function returns a dict with `intent`, `matched_tools`, `mutating`, and `missing_capability`.

### `harness_policy.py` — Mutating Tool Guard

The `MUTATING_TOOLS` set defines which tools perform write operations. Any matched tool found in this set causes the gate to set `mutating: True`, triggering a confirmation flow before execution.

### `history_budget.py` — Context Window Management

This module trims conversation history to fit within the model's token limit, ensuring the prompt + system message + history stays within bounds.

### Wiki Planner (`_wiki_planner.py`)

The wiki planner watches key files for changes and triggers [RAG](/06-learning/how-rag-works) re-indexing. It tracks:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- The `tools/` directory for registry updates

---

## 3. Deployment & Wiring

### File Layout

| Path | Role |
|------|------|
| `lab-runner/router_triage.py` | Tier classification |
| `lab-runner/capability_gate.py` | Intent + tool matching |
| `lab-runner/history_budget.py` | Context budget |
| `lab-runner/runner.py` | Prompt dispatch |
| `lab-runner/tools/` | Tool registry directory |
| `lab-runner/tools/sync_rag.py` | RAG sync to Qdrant |
| `lab-runner/tools/_wiki_planner.py` | Wiki change watcher |

### Configuration

- **`ROUTER_URL`** — Imported from `config.py`; points to the OpenAI-compatible endpoint for the 3B routing model.
- **`REGISTRY`** — Imported from `tools/__init__.py`; a dictionary mapping tool names to metadata (including `desc`).
- **`MUTATING_TOOLS`** — Imported from `harness_policy.py`; a set of tool names that require confirmation.

### RAG Sync

`sync_rag.py` indexes wiki pages, repo files, and documentation into **Qdrant**. The `_wiki_planner.py` module defines watch lists so that changes to core files or the `tools/` directory trigger re-indexing, keeping the vector store current.

### Ports & Endpoints

The `ROUTER_URL` exposes standard OpenAI-compatible endpoints (`/chat/completions`, `/models`). No additional ports are required beyond the model server and Qdrant vector store.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory used to load model weights. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **Tier-0** | The first processing layer; lightweight routing/triage before heavier models engage. |
| **REGISTRY** | A Python dictionary of all available tools, keyed by name, with metadata like descriptions. |
| **MUTATING_TOOLS** | A set of tool names that perform write/modify operations, requiring user confirmation. |
| **CORE_GROUNDING_TOOLS** | Tools always injected into the candidate list so the model can always read files, inventory, and search. |
| **Intent** | The classification result: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools matched), or `ACTION_MISSING` (no tool can fulfill the request). |
| **Stem matching** | A fuzzy matching technique that truncates words to 5 characters and scores overlap against tool names/descriptions. |
| **ROUTER_URL** | The base URL of the OpenAI-compatible API endpoint serving the lightweight routing model. |

---
*Curated by Raphael from Git + RAG on 2026-12-23 03:33 PM EST.*
