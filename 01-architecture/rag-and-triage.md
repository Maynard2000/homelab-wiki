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

The `classify_tier(prompt)` function uses a deterministic, rule-based strategy:

**Explicit model tags** — Users can force a tier by prefixing their prompt:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@7b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@architect`, `@think` | STRATEGY |

**Trivial chat detection** — Greetings like "hi", "hello", "thanks", "ping", "ok" are short-circuited to CHAT.

**Default fallback** — All substantive requests default to **STRATEGY**, routing to the AI Architect (agx-orin) for grounded reasoning and tool accuracy. This is a deliberate design choice: rather than risking under-routing, the system errs toward the most capable model.

### capability_gate.py — Intent & Tool Matching

The `evaluate_capability_gate()` function performs multi-stage matching:

**Stage 1 — Tool creation flow.** If the prompt contains creation cues ("make a tool", "build a tool", "new tool") or confirms a prior offer (`"via create_tool if you confirm"`), the gate immediately returns `ACTION_AVAILABLE` with `create_tool` as the matched tool and `mutating: True`.

**Stage 2 — Confirmation replay.** If the previous assistant message offered a mutating action (`"ready to execute this task. please confirm"`) and the user replies with a confirmation word ("yes", "confirm", "go ahead", "do it", "proceed"), the gate re-evaluates the *previous user prompt* and returns its matched tools with `mutating: True`.

**Stage 3 — Registry keyword matching.** The function scans the prompt for exact tool names from `REGISTRY` using word-boundary regex. It then applies a **stem-based fuzzy scorer**: words of 3+ characters (excluding a stop-word list) are stemmed to 5 characters and scored against each tool's name and description. The top 6 scored tools are appended.

**Stage 4 — Core grounding injection.** Regardless of matching, the function always injects `CORE_GROUNDING_TOOLS` into the matched set:

```
read_inventory, read_file, repo_map, grep_repo,
rag_search, wiki_search, find_tool,
search_output, read_output
```

This guarantees the model always has access to grounding tools for factual answers.

**Mutating detection.** The final `mutating` flag is set to `True` if any matched tool appears in `MUTATING_TOOLS` (imported from `harness_policy`).

### history_budget.py — Context Window Management

This module trims conversation history to stay within the model's token limit, preventing context overflow during multi-turn sessions.

### Tool Registry (`tools/`)

The `REGISTRY` dict (imported from `tools/__init__.py`) maps tool names to metadata including descriptions. Tools are watched by the wiki planner for documentation sync. The registry is the single source of truth for what actions the system can perform.

---

## 3. Deployment & Wiring

### File Watch & Sync

The wiki planner (`_wiki_planner.py`) monitors these files for changes and triggers documentation regeneration:

| Watched Files | Wiki Slug |
|---------------|-----------|
| `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py` | Core architecture page |
| `tools/` directory | `tools/03-tool-registry.md` |

### RAG Pipeline

`sync_rag.py` indexes documentation into **Qdrant** (vector database). The `rag_search` tool queries this index at inference time, providing grounded answers from homelab docs, wiki pages, and repo files.

### Model Routing

The `ROUTER_URL` (from `config.py`) points to the lightweight 3B model endpoint. The capability gate's `GATE_PROMPT` instructs this model to classify intent into strict JSON:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true/false,
  "missing_capability": "phrase or null"
}
```

Classification rules:
- **REASONING** — Conceptual questions needing no live cluster data, repo scan, files, wiki, memory, or history.
- **ACTION_AVAILABLE** — Requests to scan, audit, check, verify, inspect, read, or list live state where a registry tool matches.
- **ACTION_MISSING** — External actions or hardware control that no tool can perform.

### Key Imports & Dependencies

| Module | Provides |
|--------|----------|
| `config.py` | `ROUTER_URL` endpoint |
| `tools/__init__.py` | `REGISTRY` dict |
| `harness_policy.py` | `MUTATING_TOOLS` set |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store before generating an answer, grounding responses in real data. |
| **Qdrant** | An open-source vector database used to store and query document embeddings for RAG. |
| **REGISTRY** | The Python dict mapping tool names to metadata; the authoritative list of actions the system can take. |
| **MUTATING_TOOLS** | A set of tool names that modify state (write files, run commands) vs. read-only tools. Triggers confirmation flows. |
| **ROUTER_URL** | The HTTP endpoint (OpenAI-compatible) for the lightweight 3B routing model. |
| **Tier 0** | The first processing layer — triage and routing before any heavy model sees the prompt. |
| **Stem matching** | Truncating words to 5 characters for fuzzy comparison, allowing partial matches between prompt words and tool descriptions. |
| **CORE_GROUNDING_TOOLS** | Tools always injected into the matched set (e.g., `rag

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:29 AM EST.*
