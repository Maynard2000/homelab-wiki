# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the [Tier-0](/glossary#tier-0) intelligence layer of **lab-runner**. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

The `classify_tier(prompt)` function uses explicit user overrides via `@`-mentions, then falls back to heuristic rules:

| Trigger | Tier |
|---------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |
| Trivial greetings (`hi`, `ok`, `thanks`) | CHAT |
| **Default (all else)** | **STRATEGY** |

The default routes all substantive requests to the AI Architect (`agx-orin`) for grounded reasoning and tool accuracy. This is a deliberate design choice: rather than risk under-routing complex prompts, everything non-trivial goes to the strongest model.

### `capability_gate.py` — Intent & Tool Matching

The `evaluate_capability_gate()` function performs three jobs:

1. **Create-tool detection** — Recognizes cues like `"make a tool"`, `"scaffold a tool"`, or confirmation phrases (`"yes"`, `"go ahead"`, `"proceed"`) following a prior offer to create a tool. Returns `ACTION_AVAILABLE` with `create_tool` matched and `mutating: True`.

2. **Mutation confirmation** — If the previous assistant message offered to execute a mutating task (`"ready to execute this task. please confirm"`), and the user confirms, the gate re-evaluates the original prompt and marks the result as mutating.

3. **Stem-based tool scoring** — For all other prompts, it:
   - Directly matches tool names appearing verbatim in the prompt.
   - Extracts word stems (first 5 characters for words ≥6 chars) from the prompt, filtering stop words.
   - Scores each registry tool by stem overlap against its name and description.
   - Takes the top 6 scored tools.
   - Always appends **core grounding tools**: `read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`.

The return dict contains `intent`, `matched_tools`, `mutating` (boolean), and `missing_capability`.

### `harness_policy.py` — Mutating Tool List

`MUTATING_TOOLS` is imported from `harness_policy` and defines which tools perform write operations. Any matched tool appearing in this set flips the `mutating` flag to `True`, triggering a confirmation gate before execution.

### Tool Registry (`tools/REGISTRY`)

The `REGISTRY` dict maps tool names to metadata including a `desc` field used for stem-matching. Tools are watched by the wiki planner under the `tools/` directory, and the registry is the single source of truth for what capabilities the runner can invoke.

---

## 3. Deployment & Wiring

### Watched Files

The wiki planner (`_wiki_planner.py`) monitors these files for changes and triggers regeneration:

| Watch Group | Files |
|-------------|-------|
| Core pipeline | `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py` |
| Tool registry | `tools/` (entire directory) |

### Wiki Page Generation

The planner defines wiki slugs with associated [RAG](/06-learning/how-rag-works) queries and source files:

- **`tools/03-tool-registry.md`** — "Raphael Tool Registry" — queries RAG for `"Raphael tools registry capabilities SSH Ansible Docker wiki"`, reads `router_triage.py`, and injects a complete tool table via `_tool_table()`.
- **`runbooks/04-operations-and-roadmap.md`** — "Operational Runbooks & Future Roadmap".

### Configuration

The `ROUTER_URL` is imported from `config.py` and points to the OpenAI-compatible endpoint serving the 3B triage model. The `_ROUTER_MODEL` variable in `capability_gate.py` caches the model identifier for reuse.

### RAG Sync

`sync_rag.py` populates Qdrant with embeddings from homelab docs, wiki pages, and repo files. This enables the `rag_search` and `wiki_search` tools to return grounded, context-aware answers rather than hallucinated content.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating an answer, grounding responses in real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **Tier-0** | The first processing stage — lightweight routing/triage before any heavy model inference. |
| **Intent** | The classified purpose of a prompt: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools can help), or `ACTION_MISSING` (no tool exists). |
| **Mutating** | A flag indicating a tool will *write* or *change* state (not just read). Mutating tools require user confirmation. |
| **Stem matching** | A fuzzy text-matching technique: truncate words to their first 5 characters and check overlap against tool descriptions. |
| **Stop words** | Common English words (`the`, `and`, `for`) filtered out before matching to reduce noise. |
| **Core grounding tools** | A fixed set of tools (`read_inventory`, `rag_search`, etc.) always included in matched tools to ensure the model can access live data. |
| **`ROUTER_URL`** | The OpenAI-compatible API endpoint for the lightweight triage model, shared by both triage and capability gate. |
| **Wiki planner** | A script (`_wiki_planner.py`) that watches source files and regenerates wiki pages when code changes. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:22 PM EST.*
