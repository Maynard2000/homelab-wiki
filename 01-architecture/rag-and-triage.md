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

## 2. Configuration & Components

### router_triage.py — Tier Classification

This script classifies prompts using a **multi-layer decision cascade**:

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY.

**Layer 2 — Length heuristic.** Prompts ≥ 601 characters are automatically escalated to STRATEGY.

**Layer 3 — Keyword triggers.** Two trigger sets are checked:

- *Strategy triggers:* `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- *Tool triggers:* `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, etc. → CODE.

**Layer 4 — Short-prompt guard.** If the prompt is ≤ 4 words and contains no known target hostnames or file extensions, it's classified CHAT.

**Layer 5 — LLM fallback.** The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. If the LLM call fails, a final keyword-only fallback defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **Tool Registry** (`REGISTRY` from `tools/__init__.py`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "short phrase or null"
}
```

**Intent rules:**

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — Any request to scan, audit, check, verify, inspect, read, or list live state where a tool in `CANDIDATE_TOOLS` matches.
- **ACTION_MISSING** — User commands an external action or hardware control that no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring algorithm: it extracts stemmed words (first 5 chars for words ≥ 6 chars) from the prompt and context, scores each registry tool by name/description overlap (3× weight for name matches, 2× for description), and returns the top 8 candidates.

**Hardcoded fast-paths** bypass the [LLM](/06-learning/how-rag-works) for common patterns:

- Incident/lesson keywords (`oom`, `status=9`, `incident`, `root cause`) → auto-match `rag_search`, `read_file`, `grep_repo`.
- Wiki curation keywords → auto-match `curate_wiki`.
- Tool creation cues (`make a tool`, `build a tool`, `scaffold a tool`) → match `create_tool`.
- Confirmation cues (`yes`, `confirm`, `go ahead`, `do it`) following a prior offer → match the offered tool.

**Model discovery** (`_get_router_model`) queries `ROUTER_URL/models` at first call, caching the model ID. Falls back to `qwen2.5-3b-instruct` on failure.

### Tool Registry

The `REGISTRY` dict (imported from `tools/__init__.py`) maps tool names to metadata including `desc` (description string). Each tool is a callable module under `lab-runner/tools/`. The registry is the single source of truth for what actions the system can perform — the capability gate never invents tools outside it.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token limit, ensuring the prompt + system message + history stays under budget before dispatch to the reasoning model.

## 3. Deployment & Wiring

### File Layout

| Path | Role |
|------|------|
| `lab-runner/router_triage.py` | Tier classification |
| `lab-runner/capability_gate.py` | Intent + tool matching |
| `lab-runner/history_budget.py` | Context trimming |
| `lab-runner/runner.py` | Prompt dispatch |
| `lab-runner/tools/` | Tool implementations |
| `lab-runner/tools/sync_rag.py` | RAG index sync |
| `lab-runner/config.py` | `ROUTER_URL` and settings |

### Wiki Planner Watch List

The `_wiki_planner.py` module tracks these files for wiki regeneration triggers:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- `tools/` directory (for registry changes)

When any watched file changes, the planner queues a wiki page update via the [RAG](/06-learning/how-rag-works) pipeline.

### Network & Endpoints

- **ROUTER_URL** — OpenAI-compatible endpoint (typically a local llama.cpp or vLLM instance serving `qwen2.5-3b-instruct`). Exposes `/chat/completions` and `/models`.
- **Qdrant** — Vector database for RAG embeddings, populated by `sync_rag.py`.

### Dependencies

Both `router_triage.py` and `capability_gate.py` use only `urllib.request` (stdlib) for HTTP calls — no external HTTP libraries required. The gate imports `REGISTRY` from the tools package and `ROUTER_URL` from `config.py`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory; the scarce resource that motivates keeping small models for routing |
| **R

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:47 AM EST.*
