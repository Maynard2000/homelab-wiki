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

The `classify_tier(prompt)` function uses a two-phase strategy:

**Explicit directives** — Users can override routing with `@`-prefixed tags:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Automatic classification** — Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) map to CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model on `agx-orin`.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate(prompt, prev_assistant, prev_user)` function returns a dict with four keys:

- **`intent`** — One of `REASONING`, `ACTION_AVAILABLE`, or `ACTION_MISSING`.
- **`matched_tools`** — List of tool names from the registry relevant to the prompt.
- **`mutating`** — Boolean flag; `True` if any matched tool is in `MUTATING_TOOLS` (from `harness_policy`).
- **`missing_capability`** — Short phrase describing what the user wants but no tool can do.

#### Tool Matching Logic

The gate uses a multi-pass matching strategy:

1. **Create-tool detection** — Checks for cues like `"make a tool"`, `"build a tool"`, `"new tool"` or confirmation of a prior create offer.
2. **Confirmation replay** — If the previous assistant offered a mutating action and the user confirms (`"yes"`, `"go ahead"`, `"proceed"`), the gate re-evaluates the original prompt and marks it mutating.
3. **Exact name match** — Regex word-boundary search of each registry tool name against the prompt.
4. **Stem-based fuzzy scoring** — Extracts words ≥3 chars (excluding stop words), stems to 5 chars, then scores each registry tool by stem overlap with its name and description. Top 6 non-exact matches are appended.
5. **Core grounding tools** — Always included: `read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`.

### Tool Registry

The `REGISTRY` dict (imported from `tools/`) maps tool names to metadata including a `desc` field used for fuzzy matching. `MUTATING_TOOLS` (from `harness_policy`) is a separate set identifying tools that modify cluster state.

### history_budget.py

Manages conversation history to stay within the model's context window. It is watched alongside the core pipeline files for hot-reload during development.

---

## 3. Deployment & Wiring

### File Layout

All core modules live under `lab-runner/`:

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context window management |
| `runner.py` | Prompt dispatch |
| `web.py` | Web interface |
| `config.py` | Shared config (`ROUTER_URL`) |
| `harness_policy.py` | `MUTATING_TOOLS` set |
| `tools/` | Tool implementations + registry |
| `tools/sync_rag.py` | RAG index sync to Qdrant |

### Watched Files (Hot-Reload)

The wiki planner watches these files for changes and triggers re-sync:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`
- `tools/` directory (for tool registry changes)

### RAG Pipeline

`sync_rag.py` indexes homelab documentation, wiki pages, and repo files into **Qdrant** (vector database). The `rag_search` tool queries this index at runtime, providing grounded answers. The wiki planner generates pages with associated `rag_query` strings and `watch` lists to keep documentation in sync with code.

### Model Routing

The `ROUTER_URL` from `config.py` points to the 3B model endpoint (OpenAI-compatible). Larger models are addressed by tier:

- **CHAT** → 3B model (fast, low VRAM)
- **CODE** → 14B/7B model (tactical coding)
- **STRATEGY** → 32B+ model on `agx-orin` (grounded reasoning, full tool access)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with retrieved documents from a vector store. |
| **Qdrant** | An open-source vector database used to store and query embeddings for RAG. |
| **Tier-0** | The first processing layer; lightweight routing/triage before heavier models engage. |
| **REGISTRY** | A Python dict mapping tool names to metadata (description, etc.) used for matching. |
| **MUTATING_TOOLS** | A set of tool names that modify cluster state (as opposed to read-only tools). |
| **Intent** | Classification of a prompt as `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools can help), or `ACTION_MISSING` (no tool exists). |
| **Stem** | A truncated word form (first 5 chars) used for fuzzy matching in tool selection. |
| **Stop words** | Common English words (`the`, `and`, `for`) excluded from matching to reduce noise. |
| **Hot-reload** | Automatically re-syncing or restarting services when watched files change. |
| **OpenAI-compatible** | An API endpoint that mimics the OpenAI `/chat/completions` interface, allowing drop-in use with any OpenAI client. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:16 PM EST.*
