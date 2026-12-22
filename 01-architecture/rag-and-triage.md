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

**Pass 1 — Explicit model overrides.** Users can prefix prompts with `@`-tags to force a tier:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Pass 2 — Heuristic fallback.** Trivial greetings (`hi`, `hello`, `thanks`, `ping`, `ok`) resolve to CHAT. All other substantive requests default to **STRATEGY**, ensuring grounded reasoning and tool accuracy via the AI Architect model on `agx-orin`.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function accepts the current prompt plus optional prior assistant/user turns. It returns a dict with four keys:

- **`intent`** — `REASONING`, `ACTION_AVAILABLE`, or `ACTION_MISSING`
- **`matched_tools`** — list of tool names from the registry
- **`mutating`** — boolean flag if any matched tool is in `MUTATING_TOOLS`
- **`missing_capability`** — short phrase describing an unsupported action, or `None`

The matching logic operates in three stages:

1. **Create-tool detection.** If the user says "make a tool" / "build a tool" / "new tool" (or confirms a prior offer), `create_tool` is matched immediately with `mutating: True`.
2. **Confirmation replay.** If the previous assistant turn offered a mutating action and the user replies with a confirmation cue (`yes`, `go ahead`, `proceed`, `do it`), the gate re-evaluates the *original* prompt and marks the result as mutating.
3. **Stem-based scoring.** For all other prompts, the function tokenizes the input, strips stop words, and scores each registry tool by stem overlap against the tool name and description. The top six non-mutating candidates are appended.

Finally, **core grounding tools** are always injected:

```
read_inventory, read_file, repo_map, grep_repo,
rag_search, wiki_search, find_tool,
search_output, read_output
```

This guarantees the model can always access live cluster state, files, repos, and wiki content regardless of prompt phrasing.

### Tool Registry

The `REGISTRY` dict (imported from `tools/`) maps tool names to metadata including a `desc` field used for stem matching. The `MUTATING_TOOLS` set (from `harness_policy.py`) identifies tools that change state — these are flagged so the runner can require user confirmation before execution.

### history_budget.py — Context Window Management

`history_budget.py` trims conversation history to fit within the model's token limit, preventing context overflow during multi-turn sessions. It is watched alongside the core pipeline files for hot-reload during development.

---

## 3. Deployment & Wiring

### File Layout

All core modules live under the `lab-runner/` directory:

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context budget |
| `runner.py` | Model dispatch |
| `web.py` | Web UI / API layer |
| `config.py` | Shared config (`ROUTER_URL`) |
| `harness_policy.py` | `MUTATING_TOOLS` set |
| `tools/` | Tool implementations + registry |
| `tools/sync_rag.py` | RAG index sync |

### Watch & Hot-Reload

The wiki planner (`_wiki_planner.py`) defines explicit watch lists for live-reload during development:

- **Pipeline watch:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- **Tool registry watch:** `tools/` directory

Changes to any watched file trigger a rebuild of the relevant wiki page or tool index.

### RAG Sync

`sync_rag.py` populates a **Qdrant** vector store with embeddings from homelab docs, wiki pages, and repo files. The `rag_search` tool queries this index at inference time, providing grounded answers without hallucination.

### Model Routing

The `ROUTER_URL` in `config.py` points to the lightweight 3B model endpoint (OpenAI-compatible). Larger models are addressed by separate endpoints selected by the tier classification. The `agx-orin` node hosts the AI Architect model used for STRATEGY-tier requests.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **Tier-0** | The first processing layer; here, the fast routing/triage stage before any heavy model runs. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt for grounded answers. |
| **Qdrant** | An open-source vector database used to store and query document embeddings. |
| **REGISTRY** | A Python dict mapping tool names to metadata (description, type). The capability gate scores against it. |
| **MUTATING_TOOLS** | A set of tool names that modify state (write, delete, deploy). The gate flags these so the runner can require confirmation. |
| **CORE_GROUNDING_TOOLS** | Tools always injected into `matched_tools` so the model can always read live data (inventory, files, repos, wiki). |
| **Stem matching** | A lightweight fuzzy-match technique: truncate words to 5 characters, then score overlap against tool names/descriptions. |
| **Stop words** | Common English words (`the`, `and`, `for`) filtered out before matching to reduce noise. |
| **ROUTER_URL** | The base URL of the OpenAI-compatible endpoint serving the lightweight 3B routing model. |
| **agx-or

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:30 AM EST.*
