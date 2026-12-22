# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **[Capability Gate](/glossary#capability-gate)** subsystem is the [Tier-0](/glossary#tier-0) intelligence layer of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

The `classify_tier(prompt)` function uses a deterministic, rule-based approach — no LLM call is needed for routing:

- **Explicit model tags** in the prompt (`@router`, `@3b`, `@14b`, `@32b`, `@strategist`, `@architect`, etc.) force a specific tier.
- **Trivial greetings** (`hi`, `hello`, `thanks`, `ping`) resolve to `CHAT`.
- **All substantive requests default to `STRATEGY`**, ensuring they reach the AI Architect model on `agx-orin` for grounded reasoning and tool accuracy.

This conservative default means the system never accidentally downgrades a complex request to a lightweight model.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function returns a structured dict with four fields:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | What kind of work is needed |
| `matched_tools` | list of tool names | Registry tools relevant to the prompt |
| `mutating` | `True` / `False` | Whether any matched tool changes state |
| `missing_capability` | string or `None` | What the system cannot do |

The matching logic works in three passes:

1. **Explicit cues** — Checks for `create_tool` triggers (e.g., "make a tool", "build a tool") and confirmation flows ("yes", "confirm", "go ahead") that replay a prior gate evaluation.
2. **Registry name matching** — Scans the prompt for exact tool names from `REGISTRY` using word-boundary regex.
3. **Stem-based fuzzy scoring** — Extracts meaningful words (≥3 chars, stop-word filtered), stems them to 5 characters, and scores each registry tool by how many stems appear in its name or description. The top 6 candidates are appended.

Finally, **`CORE_GROUNDING_TOOLS`** (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) are always injected into the matched set, guaranteeing the model can always ground its answers in live data.

### Tool Registry & Mutating Tools

The `REGISTRY` dict (imported from `tools/__init__.py`) maps tool names to metadata including descriptions. The `MUTATING_TOOLS` set (from `harness_policy.py`) identifies tools that perform write operations — these are flagged so the runner can require user confirmation before execution.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the target model's token limit, preventing context overflow while preserving the most recent and relevant turns.

---

## 3. Deployment & Wiring

### File Watch & Reload

The `_wiki_planner.py` configuration defines a **watch list** for hot-reload:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

Changes to any of these files trigger a reload, ensuring the routing pipeline stays current without a full restart.

### Wiki Page Sync

The planner also manages wiki page generation with [RAG](/06-learning/how-rag-works) queries for each section:

| Slug | RAG Query Focus |
|------|----------------|
| `tools/03-tool-registry.md` | Raphael tools, SSH, Ansible, Docker, wiki |
| `runbooks/04-operations-and-roadmap.md` | Operations and future roadmap |

Each wiki page entry specifies which source files to read and which directories to watch for changes.

### Key Imports & Dependencies

- `config.ROUTER_URL` — OpenAI-compatible endpoint for the 3B triage model.
- `tools.REGISTRY` — Central tool registry dictionary.
- `harness_policy.MUTATING_TOOLS` — Set of state-changing tool names.
- `urllib.request` — HTTP calls to the router model (no external HTTP library needed).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory so large models aren't crowded out. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector database and injecting them into the prompt so the model answers from real data, not just training memory. |
| **Qdrant** | An open-source vector database that stores document embeddings for fast similarity search. |
| **Tier-0** | The first processing stage — lightweight routing/triage before any heavy model is invoked. |
| **REGISTRY** | A Python dictionary mapping tool names to their metadata (description, type). It's the single source of truth for what tools exist. |
| **MUTATING_TOOLS** | A set of tool names that change system state (write files, restart services). The gate flags these so the runner can ask for confirmation. |
| **CORE_GROUNDING_TOOLS** | A tuple of tools always included in matched results — ensures the model can always read files, search the wiki, or query the inventory. |
| **Stem matching** | A fuzzy text technique: truncate words to their first 5 characters so "deploying" matches "deploy" without needing full lemmatization. |
| **ROUTER_URL** | The HTTP endpoint (OpenAI-compatible `/chat/completions`) for the small 3B model used by triage and the capability gate. |
| **Intent classification** | Determining whether a prompt needs pure reasoning (`REASONING`), a tool that exists (`ACTION_AVAILABLE`), or something impossible (`ACTION_MISSING`). |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:10 AM EST.*
