# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the **Tier-0 intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

This script classifies every incoming prompt into one of three tiers using a **fast-path heuristic cascade** before falling back to the 3B model:

1. **Explicit model tags** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy triggers** — Keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt heuristic** — Prompts ≤ 4 words with no known target host or file extension default to CHAT.
4. **Tool triggers** — Keywords like `hardware`, `status`, `scan`, `check`, `rag`, `wiki`, `deploy`, `git`, `gpu` route to CODE.
5. **LLM fallback** — If no heuristic fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the tier keyword.
6. **Final fallback** — If the [LLM](/06-learning/how-rag-works) call fails, a secondary trigger check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate performs a second classification pass. It builds a **candidate tool list** from the `REGISTRY` using `_top_candidates()`, which scores tools by stem-matching against the prompt and prior context (current-prompt stems score 3×, context stems score 2×). The top 8 candidates are passed to the LLM with a structured prompt requesting strict JSON output:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true/false,
  "missing_capability": "short phrase or null"
}
```

**Intent rules:**

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Request to scan, audit, check, inspect, read, or list live state AND a matching tool exists.
- **ACTION_MISSING** — User commands an action no tool can perform (hardware control, external [API](/glossary#api)).

**Mutation detection** — `mutating` is set to `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The gate also includes **shortcut rules** for common patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-route to `rag_search`, `read_file`, and `grep_repo` without an LLM call.

The `_get_router_model()` function queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

### Tool Registry

The `REGISTRY` (imported from `tools/`) is a dictionary mapping tool names to metadata including `desc` (description). Tools are matched by stem overlap against the user prompt. The wiki planner (`_wiki_planner.py`) watches `tools/` for changes and indexes the registry for RAG queries.

---

## 3. Deployment & Wiring

### Watched Files

The wiki planner monitors these files for changes and triggers re-indexing:

| File | Role |
|------|------|
| `capability_gate.py` | Intent classification |
| `router_triage.py` | Tier routing |
| `history_budget.py` | Context window mgmt |
| `web.py` | Web interface |
| `runner.py` | Model dispatch |
| `sync_rag.py` | RAG vector sync |

### Endpoint Configuration

All routing components depend on a single `ROUTER_URL` from `config.py`. This endpoint must expose:

- **`GET /models`** — Returns available model IDs (used by `_get_router_model()`).
- **`POST /chat/completions`** — OpenAI-compatible chat endpoint (used by both triage and capability gate).

Timeouts are tight: 2.0s for model discovery, 2.5s for triage inference. This ensures the routing layer adds minimal latency even when the backend is under load.

### Pipeline Flow

```
User Prompt
  → router_triage.classify_tier()     → CHAT | CODE | STRATEGY
  → capability_gate.evaluate_capability_gate() → intent + tools
  → history_budget (trim context)
  → runner.py (dispatch to model/tool)
```

The `evaluate_capability_gate()` function accepts `prev_assistant` and `prev_user` strings for conversational context, enabling it to detect confirmation flows (e.g., user says "yes" after the assistant offered to create a tool via `create_tool`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. Isolating the router to a 3B model keeps VRAM free for larger reasoning models. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store (Qdrant) to ground LLM answers in real data. |
| **Tier-0** | The first processing layer; lightweight routing/triage before any heavy model inference. |
| **CHAT / CODE / STRATEGY** | Three complexity tiers. CHAT = casual conversation; CODE = single-file ops; STRATEGY = multi-file architecture work. |
| **REASONING** | Intent meaning no live system access is needed — pure knowledge work. |
| **ACTION_AVAILABLE** | Intent meaning the user wants to inspect/act on live systems AND a matching tool exists. |
| **ACTION_MISSING** | Intent meaning the user wants something no registered tool can do. |
| **Mutating** | Flag indicating the request will change state (write, deploy, restart, delete). |
| **REGISTRY** | The Python dictionary of all available tools with their names and

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:17 PM EST.*
