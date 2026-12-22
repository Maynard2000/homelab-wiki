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

### router_triage.py — Tier Classification

The `classify_tier(prompt)` function uses a two-pass strategy:

**Pass 1 — Explicit directives.** The user can override automatic routing by embedding a tag in their prompt:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Pass 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) are classified as CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model on `agx-orin`.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function accepts the current prompt plus optional `prev_assistant` and `prev_user` context. It returns a dict with four fields:

- **`intent`** — `REASONING`, `ACTION_AVAILABLE`, or `ACTION_MISSING`
- **`matched_tools`** — list of tool names from the registry
- **`mutating`** — boolean flag if any matched tool is in `MUTATING_TOOLS`
- **`missing_capability`** — short phrase describing an unavailable action, or `None`

The gate prompt (used when calling the 3B model) enforces strict JSON output with classification rules:

- **REASONING**: Purely conceptual questions needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE**: Any request to scan, audit, check, verify, inspect, read, or list live state where a tool in `CANDIDATE_TOOLS` matches.
- **ACTION_MISSING**: User commands an external action or hardware control that no registered tool can perform.

### Tool Matching Logic (Python-side)

The Python implementation in `capability_gate.py` performs matching without an LLM call:

1. **Create-tool detection** — checks for cues like `"make a tool"`, `"create a tool"`, `"scaffold a tool"` or confirmation of a prior offer.
2. **Confirmation replay** — if the previous assistant offered a mutating action and the user confirms (`"yes"`, `"go ahead"`, `"proceed"`), the gate re-evaluates the original prompt and marks `mutating: True`.
3. **Exact name match** — regex word-boundary search for tool names in the prompt.
4. **Stem scoring** — remaining registry tools are scored by stem overlap (5-char stems) against tool name + description. Top 6 non-mutating candidates are appended.
5. **Core grounding tools** — `read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output` are always included if registered.

### Tool Registry

The `REGISTRY` dict (imported from `tools/`) maps tool names to metadata including a `desc` field. The `MUTATING_TOOLS` set (from `harness_policy`) identifies tools that change state. The wiki planner watches `tools/` for registry changes and generates the Raphael Tool Registry page via `_tool_table()`.

---

## 3. Deployment & Wiring

### File Watch & Reload

The wiki planner (`_wiki_planner.py`) monitors these files for changes and triggers regeneration:

| Watched Files | Triggers |
|---------------|----------|
| `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py` | Core pipeline docs |
| `tools/` directory | Tool registry page |

### Imports & Dependencies

```
capability_gate.py
  ├── config.ROUTER_URL        # OpenAI-compatible endpoint
  ├── tools.REGISTRY           # Tool name → metadata dict
  └── harness_policy.MUTATING_TOOLS  # State-changing tool set
```

The `ROUTER_URL` is configured in `config.py` and points to the 3B model's inference server. The gate uses `urllib.request` for direct HTTP calls — no external SDK dependency.

### RAG Pipeline Integration

`sync_rag.py` indexes documentation into Qdrant. The `rag_search` tool is part of `CORE_GROUNDING_TOOLS`, ensuring every capability gate evaluation includes retrieval-augmented context. This grounds answers in actual homelab documentation rather than model hallucination.

### Context Budget

`history_budget.py` (watched alongside the core pipeline) manages conversation history length to stay within the model's context window. It works in concert with the capability gate — once tools are matched, the runner assembles a prompt within budget constraints before dispatching to the target model.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **Tier-0** | The first processing layer; routing/triage before any heavy model inference. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **REGISTRY** | A Python dict mapping tool names to metadata (description, etc.) — the canonical list of available tools. |
| **MUTATING_TOOLS** | A set of tool names that modify state (write files, run commands) vs. read-only tools. |
| **CORE_GROUNDING_TOOLS** | Tools always included in matched set to ensure grounded answers (inventory, files, repo, RAG, wiki). |
| **ROUTER_URL** | The HTTP endpoint of the lightweight 3B model server, OpenAI-compatible. |
| **Intent** | Classification of what the user wants: pure reasoning, an available action, or an impossible action. |
| **Stem scoring** | A lightweight text-matching technique: truncate words to 5 chars and count overlaps against tool descriptions. |
| **Tier (CHAT/CODE/STRATEGY

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:42 PM EST.*
