# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the **[Tier-0](/glossary#tier-0) intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

This script classifies every incoming prompt into one of three tiers using a **fast-path heuristic layer** before falling back to the 3B model:

**Heuristic rules (evaluated in order):**

- **Explicit model tags**: `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Length override**: prompts ≥ 601 characters auto-escalate to STRATEGY.
- **Strategy triggers**: keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` → STRATEGY.
- **Short-prompt guard**: ≤ 4 words with no known target (hostnames, file extensions) → CHAT.
- **Tool triggers**: keywords like `hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `restart` → CODE.

**Fallback**: If no heuristic fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns a single word. If the call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate performs two jobs:

**A. Candidate Tool Selection (`_top_candidates`)**

A lightweight TF-style scorer matches prompt words against the `REGISTRY` dictionary (tool name + description). Stop words are filtered, stems are truncated to 5 characters, and the top 8 candidates are returned. This avoids sending the full tool list to the LLM.

**B. Intent Classification (`evaluate_capability_gate`)**

The gate prompt instructs the 3B model to return strict JSON:

```json
{
  "intent": "REASONING" | "ACTION_AVAILABLE" | "ACTION_MISSING",
  "matched_tools": ["name"],
  "mutating": bool,
  "missing_capability": "short phrase or null"
}
```

**Classification rules:**

- **[REASONING](/glossary#reasoning)** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **[ACTION_AVAILABLE](/glossary#action-available)** — Request to scan, audit, check, inspect live state AND a tool matches.
- **[ACTION_MISSING](/glossary#action-missing)** — User commands an action no tool can perform.
- **mutating: true** — Only if user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Hardcoded fast-paths** bypass the [LLM](/06-learning/how-rag-works) for specific patterns:

- Incident keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) → auto-match `rag_search`, `read_file`, `grep_repo`.
- Wiki curation keywords → auto-match `curate_wiki`.
- Tool creation flows (`make a tool`, `create a tool`) with confirmation detection via `prev_assistant` context.

### history_budget.py — Context Window Management

Manages conversation history to stay within the model's token limit. Referenced in the wiki planner's watch list alongside `runner.py` and `web.py`, ensuring it's tracked for RAG sync.

### Tool Registry (`tools/`)

The `REGISTRY` dictionary (imported from `tools/__init__.py`) maps tool names to metadata including descriptions. The wiki planner references a `tools/03-tool-registry.md` page that documents the complete tool table, watching the `tools/` directory for changes.

---

## 3. Deployment & Wiring

### File Structure

```
lab-runner/
├── router_triage.py
├── capability_gate.py
├── history_budget.py
├── runner.py
├── web.py
├── config.py          # ROUTER_URL definition
└── tools/
    ├── __init__.py    # REGISTRY dict
    ├── sync_rag.py
    └── _wiki_planner.py
```

### Wiki Planner Watch List

The `_wiki_planner.py` tracks these files for automatic RAG re-indexing:

| Watched Files | Triggers Re-index |
|---------------|-------------------|
| `capability_gate.py`, `router_triage.py` | Gate logic changes |
| `history_budget.py`, `web.py`, `runner.py` | Pipeline changes |
| `sync_rag.py` | RAG pipeline changes |
| `tools/` directory | Registry updates |

### Endpoint Configuration

- **`ROUTER_URL`** — Defined in `config.py`, points to the OpenAI-compatible endpoint serving `qwen2.5-3b-instruct`.
- **Model discovery** — `_get_router_model()` queries `{ROUTER_URL}/models` with a 2-second timeout, falling back to the hardcoded default.
- **Triage call** — POST to `{ROUTER_URL}/chat/completions`, 2.5-second timeout, `max_tokens: 6`.

### RAG Integration

`sync_rag.py` populates a Qdrant vector store with wiki pages, repo files, and documentation. The `rag_search` tool is auto-matched when incident-related keywords appear, enabling grounded answers without LLM hallucination.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping a small model loaded separately so large models can be swapped in without conflict. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt so the LLM answers from real data. |
| **TF-style scoring** | Term Frequency scoring — counting keyword matches between prompt and tool descriptions to rank relevance without embeddings. |
| **REGISTRY** | The Python dictionary mapping tool names to metadata (description, handler). Central source of truth for what tools exist. |
| **Qdrant** | An open-source vector database used to store and query document embeddings for RAG. |
| **Tier-0** | The first processing

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:55 PM EST.*
