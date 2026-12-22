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

### router_triage.py — Tier Classification

The `classify_tier(prompt)` function uses a two-pass strategy:

**Pass 1 — Explicit directives.** The user can override routing with `@`-prefixed tags:

| Tag(s) | Tier |
|--------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Pass 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) resolve to CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model on `agx-orin`.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function accepts the current prompt plus optional `prev_assistant` and `prev_user` strings for multi-turn confirmation flows. It returns a dict with four keys:

| Key | Values |
|-----|--------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` |
| `matched_tools` | List of tool names from `REGISTRY` |
| `mutating` | `True` if any matched tool is in `MUTATING_TOOLS` |
| `missing_capability` | Short phrase or `None` |

**Matching logic proceeds in three stages:**

1. **Explicit tool invocation.** If the prompt contains a tool name (word-boundary regex match against `REGISTRY` keys), that tool is added directly.
2. **Stem-based fuzzy scoring.** Remaining registry entries are scored by comparing 5-character stems of prompt words against tool names and descriptions. Stop words (`the`, `and`, `for`, …) are excluded. The top 6 non-mutating candidates are appended.
3. **Core grounding injection.** A fixed set of **CORE_GROUNDING_TOOLS** (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) is always appended if present in the registry, guaranteeing the model can always ground its answers.

**Confirmation flow.** The gate tracks two-turn confirmation patterns:

- If the previous assistant message contained `"via create_tool if you confirm"` and the user replies with a confirmation cue (`yes`, `confirm`, `go ahead`, `do it`, `proceed`, `stage it`, `please do`), the gate returns `ACTION_AVAILABLE` with `create_tool` matched and `mutating: True`.
- If the previous assistant offered `"ready to execute this task. please confirm"`, the gate re-evaluates the *previous user prompt* to recover the original tool match, then returns `mutating: True`.

### Tool Registry

The `REGISTRY` dict (imported from `tools/__init__.py`) maps tool names to metadata including a `desc` field used for fuzzy scoring. The `MUTATING_TOOLS` set (from `harness_policy.py`) identifies tools that perform write operations — these are always included in candidate matching and flagged in the gate output so the runner can require explicit user confirmation before execution.

### history_budget.py

Manages the conversation context window by trimming older messages to stay within the model's token limit. It is watched alongside the core pipeline files for hot-reload during development.

---

## 3. Deployment & Wiring

### File Layout

All core modules live under the `lab-runner/` directory:

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context window management |
| `runner.py` | Prompt dispatch & execution |
| `web.py` | Web interface layer |
| `config.py` | Shared config (`ROUTER_URL`, etc.) |
| `harness_policy.py` | `MUTATING_TOOLS` definitions |
| `tools/` | Tool implementations & registry |
| `tools/sync_rag.py` | RAG index sync to Qdrant |

### Watched Files for Hot-Reload

The wiki planner (`_wiki_planner.py`) declares a watch list for live regeneration:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- `tools/` directory (for tool registry changes)

When any watched file changes, the corresponding wiki page is re-scheduled for regeneration, ensuring documentation stays in sync with code.

### RAG Pipeline

`sync_rag.py` indexes homelab documentation, wiki pages, and repository files into **Qdrant** (vector database). The `rag_search` tool queries this index at inference time, providing grounded answers. The wiki planner generates pages with associated `rag_query` strings (e.g., `"Raphael tools registry capabilities SSH Ansible Docker wiki"`) that seed the index with relevant search terms.

### Routing Endpoint

`ROUTER_URL` (defined in `config.py`) points to the OpenAI-compatible endpoint serving the 3B triage model. Both `router_triage.py` and `capability_gate.py` import this URL. The endpoint exposes standard `/chat/completions` and `/models` routes, allowing the gate to use structured JSON prompts (as defined in `GATE_PROMPT`) for intent classification.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **Tier-0** | The first processing stage; lightweight routing/triage before heavier models engage. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **Qdrant** | An open-source vector database used to store and query document embeddings for RAG. |
| **REGISTRY** | The Python dict mapping tool names to metadata (description, etc.) in `tools/__init__.py`. |
| **MUTATING_TOOLS** | A set

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:05 PM EST.*
