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

The `classify_tier(prompt)` function uses explicit user directives and heuristics:

- **Explicit routing**: `@router`, `@3b` → CHAT; `@14b`, `@7b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@architect`, `@think` → STRATEGY.
- **Trivial greetings** ("hi", "hello", "thanks", "ping", "ok") → CHAT.
- **Default**: All substantive requests route to **STRATEGY** (AI Architect on `agx-orin`) for grounded reasoning and tool accuracy.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function performs deterministic, regex-based classification without calling an LLM:

1. **Create-tool detection**: Recognizes cues like "make a tool", "build a tool", "scaffold a tool" and maps them to the `create_tool` registry entry.
2. **Confirmation flow**: If the previous assistant message offered a mutating action ("Ready to execute this task. Please confirm"), a user reply of "yes", "confirm", "go ahead", etc. re-evaluates the prior prompt and marks the result as `mutating: True`.
3. **Direct tool matching**: Scans the prompt for exact tool names present in `REGISTRY`.
4. **Stem-based fuzzy matching**: Extracts meaningful words (≥3 chars, stop-word filtered), stems them to 5 characters, and scores each registry tool by overlap with its name and description. Top-scoring tools (up to 6) are appended.
5. **Core grounding tools**: Always injects `CORE_GROUNDING_TOOLS` — `read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output` — ensuring the model can always retrieve live data.

The return dict contains `intent`, `matched_tools`, `mutating` (boolean), and `missing_capability`.

### Tool Registry & Harness Policy

The `REGISTRY` (from `tools/__init__.py`) is the authoritative tool catalog. `MUTATING_TOOLS` (from `harness_policy.py`) lists tools that alter state — any match sets `mutating: True`, triggering confirmation gates before execution.

### history_budget.py — Context Window Management

Manages conversation history to stay within the model's token limit, trimming older messages while preserving recent context.

---

## 3. Deployment & Wiring

### File Watch & Reload

The `_wiki_planner.py` configuration defines a **watch list** for hot-reload:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

Changes to any watched file trigger a reload, ensuring the gate logic stays current without manual restarts.

### Wiki Page Sync

The planner also manages wiki page generation with [RAG](/06-learning/how-rag-works) queries for each section:

| Slug | RAG Query Focus |
|------|----------------|
| `tools/03-tool-registry.md` | SSH, Ansible, Docker, wiki |
| `runbooks/04-operations-and-roadmap.md` | Operations, roadmap |

Each page entry specifies source files, extra context injection (e.g., `_tool_table()`), and watch paths.

### Ports & Endpoints

- **`ROUTER_URL`** (from `config.py`): OpenAI-compatible endpoint serving the 3B triage model. Supports `/chat/completions` and `/models`.
- **Qdrant**: Vector database for RAG index, populated by `sync_rag.py`.

### Import Chain

```
capability_gate.py
  ├── config.ROUTER_URL
  ├── tools.REGISTRY
  └── harness_policy.MUTATING_TOOLS
```

The gate is purely deterministic — no LLM call is needed for tool matching. The LLM-based `GATE_PROMPT` (JSON classification) serves as a fallback or secondary validation path when the heuristic matcher is insufficient.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The first processing layer; lightweight routing/triage before heavier models engage. |
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **REGISTRY** | The Python dictionary cataloging all available tools and their metadata. |
| **MUTATING_TOOLS** | A curated list of tools that change system state (e.g., restart services, write files), requiring user confirmation. |
| **CORE_GROUNDING_TOOLS** | Tools always injected into matched results so the model can always read live inventory, files, repos, and wiki. |
| **Intent** | Classification of a prompt as `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools can help), or `ACTION_MISSING` (no tool exists). |
| **Stem matching** | Truncating words to 5 characters to catch morphological variants (e.g., "deploy" → "deploy" matches "deployment"). |
| **Qdrant** | An open-source vector database used to store and query document embeddings for RAG. |
| **Hot-reload** | Automatically reloading code when watched files change, avoiding manual restarts. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:34 AM EST.*
