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

The `classify_tier(prompt)` function uses a deterministic, rule-based approach — no LLM call is needed for routing:

- **Explicit model tags** in the prompt (`@router`, `@3b` → CHAT; `@14b`, `@7b` → CODE; `@32b`, `@strategist`, `@think` → STRATEGY) override all heuristics.
- **Trivial greetings** ("hi", "hello", "thanks", "ping") are short-circuited to CHAT.
- **Default fallback**: all substantive requests route to **STRATEGY** (the AI Architect on `agx-orin`), ensuring grounded reasoning and tool accuracy by default.

### capability_gate.py — Intent & Tool Matching

`evaluate_capability_gate(prompt, prev_assistant, prev_user)` returns a dict with four keys:

| Key | Values | Meaning |
|-----|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | What kind of task |
| `matched_tools` | list of tool names | Registry tools selected |
| `mutating` | `True` / `False` | Will change state? |
| `missing_capability` | string or `None` | Gap description |

The matching logic proceeds in three phases:

1. **Create-tool detection** — Cues like "make a tool", "build a tool", or confirmation phrases ("yes", "go ahead") after a prior offer trigger `create_tool` with `mutating: True`.
2. **Confirmation replay** — If the assistant previously offered a mutating action and the user confirms, the gate re-evaluates the *original* prompt and marks it mutating.
3. **Stem-based scoring** — Remaining registry tools are matched by extracting word stems (first 5 chars for words ≥6 chars), scoring against tool names and descriptions. The top 6 scored tools are appended.

**Core grounding tools** (`read_inventory`, `read_file`, `repo_map`, `grep_repo`, `rag_search`, `wiki_search`, `find_tool`, `search_output`, `read_output`) are always injected into `matched_tools` if present in the registry, guaranteeing the model can always ground its answers.

The `MUTATING_TOOLS` set (imported from `harness_policy`) determines the `mutating` flag — any matched tool in that set flips it to `True`, which triggers a confirmation gate before execution.

### history_budget.py — Context Window Management

Manages conversation history length to stay within the model's token limit, trimming older messages when the context grows too large.

### Tool Registry (`tools/`)

The `REGISTRY` dict (imported from `tools/__init__.py`) maps tool names to metadata including descriptions. Tools are watched by the wiki planner for documentation sync — any change under `tools/` triggers a RAG re-index via the `_wiki_planner.py` configuration.

---

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` configuration defines file watchers that trigger documentation regeneration:

| Watch Target | Triggers |
|-------------|----------|
| `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py` | Core pipeline docs |
| `tools/` directory | Tool registry docs |

### Key Files in the Pipeline

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context window trimming |
| `runner.py` | Model dispatch |
| `web.py` | Web interface layer |
| `tools/sync_rag.py` | RAG index sync |
| `harness_policy.py` | Mutating tool definitions |
| `config.py` | `ROUTER_URL` and shared config |

### RAG Pipeline

`sync_rag.py` populates a **Qdrant** vector database with homelab documentation, wiki pages, and repository files. The `rag_search` tool queries this index during `ACTION_AVAILABLE` flows, providing grounded context to the reasoning model.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping a small model resident so large models can load/unload without contention. |
| **Tier-0** | The first processing stage — lightweight routing/triage before any heavy model is invoked. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt for grounded answers. |
| **Qdrant** | An open-source vector database used to store and query embeddings for the RAG pipeline. |
| **REGISTRY** | The Python dict mapping tool names to metadata (description, category). Central source of truth for available tools. |
| **MUTATING_TOOLS** | A set of tool names that change system state (write, delete, restart). Matched tools in this set flag `mutating: True`, requiring user confirmation. |
| **CORE_GROUNDING_TOOLS** | Tools always injected into matched results (`rag_search`, `read_file`, etc.) so the model can always retrieve real data. |
| **Intent** | The classification of a prompt: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools can help), or `ACTION_MISSING` (no tool exists). |
| **Stem matching** | A lightweight text-matching technique — truncating words to their first 5 characters to catch prefixes (e.g., "deploy" → "deploy", "deployment" → "deploy"). |
| **ROUTER_URL** | The OpenAI-compatible API endpoint for the small routing model, configured in `config.py`. |
| **Tier classification** | Routing a prompt to CHAT (greetings), CODE (coding tasks), or STRATEGY (complex reasoning) based on rules and explicit tags. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:13 AM EST.*
