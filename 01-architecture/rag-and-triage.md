# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **[Capability Gate](/glossary#capability-gate)** subsystem is the **Tier-0 intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

This script classifies prompts using a **three-stage cascade**:

1. **Explicit directives** — User-supplied `@` tags override everything: `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Keyword heuristics** — A trigger-word scan catches common patterns without any model call. Strategy triggers include `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`. Tool triggers include `hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, `service`. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.
3. **LLM fallback** — If heuristics are ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. If the model call fails, a final keyword fallback defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a model tier, the capability gate determines **what the prompt actually needs**:

- **`REASONING`** — Purely conceptual questions, math, or standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **`ACTION_AVAILABLE`** — Any request to scan, audit, check, verify, inspect, read, or list live state **and** a matching tool exists in the registry.
- **`ACTION_MISSING`** — User commands an external action or hardware control that no registered tool can perform.

The gate also outputs a `mutating` boolean (true only for explicit write/edit/deploy/delete/commit requests) and a `missing_capability` phrase when no tool matches.

**Candidate tool selection** (`_top_candidates`) uses a lightweight stem-matching algorithm: it extracts meaningful words from the prompt (minus stop words), scores each tool in `REGISTRY` by name and description overlap, and returns the top 8 candidates. These candidates are injected into the `GATE_PROMPT` sent to the 3B model for final intent classification.

**Shortcut rules** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected when the previous assistant message offered a tool creation or mutation.

### Tool Registry

The `REGISTRY` (imported from `tools/`) is a dictionary mapping tool names to metadata including `desc` (description). Tools are watched via `_wiki_planner.py` for documentation generation. The wiki planner tracks files including `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL/models` | Model discovery (GET) |
| `ROUTER_URL/chat/completions` | OpenAI-compatible inference |

The `ROUTER_URL` is imported from `config.py` and points to the local 3B model server. Both triage and gate calls use `urllib.request` with short timeouts (2.0–2.5 s) to avoid blocking the pipeline.

### File Watch & Sync

The `_wiki_planner.py` module defines a watch list for the core pipeline files:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

Changes to these files trigger wiki regeneration and [RAG](/06-learning/how-rag-works) re-indexing, ensuring documentation stays in sync with code.

### Pipeline Flow

```
User Prompt
  → router_triage.classify_tier()     # CHAT | CODE | STRATEGY
  → capability_gate.evaluate_capability_gate()  # REASONING | ACTION_AVAILABLE | ACTION_MISSING
  → history_budget (context trimming)
  → runner.py (dispatch to model or tool)
```

The gate returns a JSON dict with `intent`, `matched_tools`, `mutating`, and `missing_capability`. The runner uses this to decide whether to call a tool, route to a reasoning model, or inform the user that no capability exists.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. Isolating the 3B router model to its own VRAM slice prevents it from competing with larger models. |
| **Tier-0** | The first processing layer; lightweight routing/triage before any heavy model is invoked. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store (Qdrant) to ground LLM answers in real data. |
| **CHAT / CODE / STRATEGY** | Three complexity tiers. CHAT = simple conversation; CODE = single-file or tool-based tasks; STRATEGY = multi-file architecture or diagnosis. |
| **REASONING** | Intent meaning no live data or tools are needed — pure LLM thinking. |
| **ACTION_AVAILABLE** | Intent where a registered tool can fulfill the request. |
| **ACTION_MISSING** | Intent where no tool exists to fulfill the request. |
| **Mutating** | A flag indicating the user wants to *change* state (write, deploy, delete) rather than just read. |
| **REGISTRY** | The Python dictionary of all available tools and their metadata, used for candidate matching. |
| **Stem matching** | A lightweight text-matching technique that truncates words to 5 characters to find overlaps without a full embedding model. |
| **Stop words** | Common English words (the, and

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:33 AM EST.*
