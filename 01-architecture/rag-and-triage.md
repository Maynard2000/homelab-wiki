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

The `classify_tier(prompt)` function uses a deterministic, rule-based approach — no LLM call is needed for triage:

- **Explicit model tags** in the prompt (`@router`, `@3b`, `@14b`, `@32b`, etc.) force a specific tier.
- **Trivial greetings** (`hi`, `hello`, `thanks`, `ping`) resolve to `CHAT`.
- **Default fallback**: all substantive requests route to `STRATEGY`, ensuring grounded reasoning and tool accuracy via the AI Architect model on `agx-orin`.

### capability_gate.py — Intent & Tool Matching

`evaluate_capability_gate(prompt)` returns a structured dict with four fields:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | What kind of request |
| `matched_tools` | list of tool names | Candidate tools for execution |
| `mutating` | `True` / `False` | Whether tools modify state |
| `missing_capability` | string or `None` | Gap description if no tool fits |

The matching logic works in three passes:

1. **Explicit cues** — Checks for `create_tool` triggers or confirmation phrases (`"yes"`, `"go ahead"`, `"proceed"`) that follow a prior offer.
2. **Registry name match** — Scans the prompt for exact tool names present in `REGISTRY`.
3. **Stem scoring** — Extracts words ≥3 chars, strips stopwords, truncates to 5-char stems, then scores each registry tool by stem overlap against its name and description. Top 6 candidates are appended.

Finally, **`CORE_GROUNDING_TOOLS`** (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) are always injected to guarantee grounding capability.

### Tool Registry & Mutating Tools

The `REGISTRY` dict (imported from `tools/`) maps tool names to metadata including descriptions. `MUTATING_TOOLS` (from `harness_policy`) lists tools that alter cluster state — any match sets `mutating: True`, triggering confirmation gates before execution.

### history_budget.py — Context Window Management

`history_budget.py` trims conversation history to fit within the model's token limit, preventing context overflow during multi-turn sessions.

---

## 3. Deployment & Wiring

### File Watch & Reload

The `_wiki_planner.py` module defines a file-watch list for live-reload during development:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

Changes to any watched file trigger a reload, ensuring the gate logic stays in sync without manual restarts.

### Wiki Page Generation

The planner maps wiki slugs to source files and RAG queries. For example, `tools/03-tool-registry.md` pulls from `router_triage.py` and injects a live tool table via `_tool_table()`, watching the entire `tools/` directory for changes.

### Key Imports & Dependencies

| Module | Imports From | Role |
|--------|-------------|------|
| `capability_gate.py` | `config`, `tools`, `harness_policy` | Gate logic |
| `router_triage.py` | (standalone) | Tier routing |
| `runner.py` | all above | Dispatch |

The `ROUTER_URL` is defined in `config.py` and points to the OpenAI-compatible endpoint serving the 3B model.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store before generating an answer, to ground responses in real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **Tier-0** | The first processing layer — lightweight routing/triage that runs before any heavy model inference. |
| **REGISTRY** | A Python dict mapping tool names to metadata (description, handler). The capability gate searches this to find matching tools. |
| **MUTATING_TOOLS** | A set of tool names that modify external state (e.g., restart services, write files). These require explicit user confirmation. |
| **CORE_GROUNDING_TOOLS** | Tools always injected into `matched_tools` so the model can always read files, search the wiki, or query inventory — preventing hallucination. |
| **Stem scoring** | A lightweight text-matching technique: truncate words to 5 characters, then count overlaps between prompt stems and tool descriptions. |
| **Intent** | Classification of a prompt as `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools can help), or `ACTION_MISSING` (no tool exists). |
| **ROUTER_URL** | The HTTP endpoint (OpenAI-compatible) for the lightweight 3B model used by both triage and capability gate. |
| **3B / 14B / 32B** | Model parameter counts (billions). Smaller = faster but less capable; larger = slower but better reasoning. |
| **systemd** | Linux service manager. lab-runner components run as systemd services for automatic restart and logging. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:54 AM EST.*
