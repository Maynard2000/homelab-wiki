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

This script classifies prompts using a **multi-layer decision cascade** that avoids calling the [LLM](/06-learning/how-rag-works) when possible:

1. **Explicit directives** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `multi-file`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `wiki`, `rag`) force CODE.
4. **Short-prompt guard** — ≤ 4 words with no known target → CHAT.
5. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` with `max_tokens: 6`, `temperature: 0.0` for deterministic single-word classification.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **Tool Registry** (`REGISTRY` from `tools/__init__.py`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true/false,
  "missing_capability": "description or null"
}
```

**Intent rules:**

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Request to scan, audit, inspect, read, or list live state AND a matching tool exists in the registry.
- **ACTION_MISSING** — User commands an action no tool can perform.

**Mutating flag** — Set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a stem-matching algorithm: it extracts meaningful words from the prompt (minus stop words), stems them to 5 characters, and scores each registry tool by name/description overlap. Current-prompt stems score 3× (name) or 2× (description); context stems score 1×. The top 8 candidates are passed to the LLM for final intent classification.

**Shortcut paths** — The gate includes fast-path rules for common patterns:
- Incident/lesson keywords (`oom`, `status=9`, `root cause`) → auto-match `rag_search`, `read_file`, `grep_repo`.
- Wiki curation keywords → auto-match `curate_wiki`.
- Tool creation flows (`create a tool`, `build a tool`) with confirmation detection via `prev_assistant` context.

### Tool Registry

The registry (`tools/__init__.py` → `REGISTRY`) is a dictionary mapping tool names to metadata (`desc`, handler function). Tools are discovered by `_wiki_planner.py` watching the `tools/` directory. Key tools include `rag_search`, `read_file`, `grep_repo`, `curate_wiki`, and `create_tool`.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible inference (3B model) |
| `/chat/completions` | Triage + gate classification |
| `/models` | Dynamic model discovery |

The `ROUTER_URL` is configured in `config.py` and points to the local inference server hosting `qwen2.5-3b-instruct`.

### File Watch & Sync

`_wiki_planner.py` defines a watch list for the core pipeline files:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

Changes to any of these trigger wiki regeneration for the relevant documentation pages.

### Model Discovery

`_get_router_model()` queries `{ROUTER_URL}/models` at runtime (2s timeout), parsing either `models` or `data` keys. It caches the result in `_ROUTER_MODEL` globally. Fallback is hardcoded to `qwen2.5-3b-instruct`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — GPU memory. "VRAM isolation" means keeping the routing model on a separate small footprint so large models get full GPU memory. |
| **Tier-0** | The first processing stage; lightweight classification before any heavy model is invoked. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store (Qdrant) to ground LLM answers in real data. |
| **REGISTRY** | The Python dictionary in `tools/__init__.py` mapping tool names to their descriptions and handler functions. |
| **Intent** | The classification result: REASONING (no action needed), ACTION_AVAILABLE (tool exists), or ACTION_MISSING (no tool can help). |
| **Mutating** | A boolean flag indicating the user wants to *change* state (write, deploy, delete) vs. read-only queries. |
| **Stem matching** | Truncating words to 5 characters to match morphological variants (e.g., "deploy" matches "deployment"). |
| **Stop words** | Common English words filtered out before scoring to reduce noise in tool matching. |
| **OpenAI-compatible** | An API endpoint that mimics OpenAI's `/chat/completions` and `/models` schema, allowing any local inference server to serve as a drop-in replacement. |
| **CHAT / CODE / STRATEGY** | The three routing tiers: CHAT = casual conversation; CODE = single-file ops or lookups; STRATEGY = multi-file architecture work. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:38 AM EST.*
