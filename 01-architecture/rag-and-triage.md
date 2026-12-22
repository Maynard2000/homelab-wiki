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

The `classify_tier(prompt)` function uses a two-pass strategy:

**Pass 1 — Explicit directives.** The user can override automatic routing by embedding a model tag in the prompt:

| Tag(s) | Tier |
|--------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Pass 2 — Heuristic fallback.** If no tag is found, trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) are classified as CHAT. All other substantive requests default to **STRATEGY**, ensuring they reach the AI Architect model on `agx-orin` for grounded reasoning and tool accuracy.

### capability_gate.py — Intent & Tool Matching

`evaluate_capability_gate(prompt, prev_assistant, prev_user)` returns a dict with four keys:

- **`intent`** — One of `REASONING`, `ACTION_AVAILABLE`, or `ACTION_MISSING`.
- **`matched_tools`** — List of tool names from the registry relevant to the prompt.
- **`mutating`** — Boolean; `True` if any matched tool is in `MUTATING_TOOLS` (from `harness_policy`).
- **`missing_capability`** — Short phrase describing what's needed when no tool can fulfill the request.

The matching logic proceeds in stages:

1. **Create-tool detection.** If the user says "make a tool", "build a tool", etc., or confirms a prior offer (`"via create_tool if you confirm"`), the gate immediately returns `ACTION_AVAILABLE` with `create_tool` matched and `mutating: True`.
2. **Confirmation replay.** If the previous assistant message offered a mutating action (`"Ready to execute this task. Please confirm"`), and the user replies with a confirmation cue (`yes`, `go ahead`, `proceed`, `do it`), the gate re-evaluates the *previous user prompt* to recover the original tool match, then marks it mutating.
3. **Direct name matching.** Tools whose names appear verbatim in the prompt (word-boundary regex) are matched first.
4. **Stem scoring.** For unmatched tools, the function extracts meaningful words (≥3 chars, minus a stop-word list), stems them to 5 characters, and scores each registry entry by how many stems appear in the tool's name or description. The top 6 scored tools are appended.
5. **Core grounding injection.** A fixed set of **CORE_GROUNDING_TOOLS** — `read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output` — are always appended if present in the registry. This guarantees the model can always ground its answers in live data.

### Tool Registry

The `REGISTRY` dict (imported from `tools/__init__.py`) maps tool names to metadata including a `desc` field used for stem scoring. `MUTATING_TOOLS` (from `harness_policy`) is a separate set identifying tools that change state (e.g., write files, run commands).

### history_budget.py

Manages the conversation context window, trimming older messages to stay within the model's token limit before dispatch.

---

## 3. Deployment & Wiring

### File Layout

All core modules live under `RUNNER_DIR`:

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context window management |
| `runner.py` | Prompt dispatch & execution |
| `web.py` | Web interface layer |
| `tools/sync_rag.py` | RAG index sync to Qdrant |

### Watch & Reload

The wiki planner (`_wiki_planner.py`) defines file-watch lists for live regeneration. The capability pipeline watches:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

The tool registry page watches the entire `tools/` directory. When any watched file changes, the corresponding wiki page is regenerated and the RAG index is updated.

### Configuration

- **`ROUTER_URL`** — imported from `config.py`; points to the OpenAI-compatible endpoint serving the 3B triage model.
- **`REGISTRY`** — imported from `tools/__init__.py`; the canonical tool manifest.
- **`MUTATING_TOOLS`** — imported from `harness_policy`; the set of state-changing tools requiring confirmation.

### RAG Pipeline

`sync_rag.py` indexes homelab documentation, wiki pages, and repo files into **Qdrant** (vector database). The `rag_search` tool queries this index at inference time, enabling grounded answers. The wiki planner also defines per-page `rag_query` strings (e.g., `"Raphael tools registry capabilities SSH Ansible Docker wiki"`) to seed relevant context during page generation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **Tier-0** | The first processing layer; lightweight routing/triage before heavy inference. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **Qdrant** | An open-source vector database used to store and query document embeddings for RAG. |
| **REGISTRY** | The Python dict mapping tool names to metadata (description, capabilities). Central manifest for all available tools. |
| **MUTATING_TOOLS** | A set of tool names that modify state (write, delete, execute). These require explicit user confirmation before running. |
| **CORE_GROUNDING_TOOLS** | A fixed set of tools always injected into the matched list so the model can always access live inventory, files, repos, and wiki data. |
| **Intent** | The classification result: `REASON

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:28 PM EST.*
