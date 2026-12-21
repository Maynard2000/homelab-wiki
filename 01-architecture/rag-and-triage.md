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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything:

| Mention | Tier |
|---------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** Hard-coded trigger lists short-circuit the LLM call:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **CHAT heuristic:** ≤ 4 words with no known host/file targets → CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `node`, `gpu`, `display`, `list`, and more.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

**Layer 4 — Default.** If the LLM call fails or returns an unparseable response, the function falls back to a final keyword check and defaults to `CODE`.

### capability_gate.py — Intent & Tool Matching

The capability gate runs **after** triage and answers three questions: *What does the user want?* (intent), *Which tools can do it?* (matched tools), and *Is it destructive?* (mutating flag).

**Intent classification** uses a structured JSON prompt (`GATE_PROMPT`) sent to the same 3B router model. The three intents are:

- **`REASONING`** — Purely conceptual questions, math, or standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **`ACTION_AVAILABLE`** — Any request to scan, audit, check, verify, inspect, read, or list live state **and** a matching tool exists in the registry.
- **`ACTION_MISSING`** — User commands an external action or hardware control that no registered tool can perform.

**Mutating flag** is set to `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Tool candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring algorithm — no embeddings required:

1. Tokenize the prompt and context, removing stop words.
2. Stem tokens to 5 characters for fuzzy matching.
3. Score each tool in `REGISTRY` by checking stems against the tool's `name` and `desc` fields (name matches score 3, description matches score 2, context-only matches score 1).
4. Return the top `k` (default 8) candidates.

**Fast-path overrides** bypass the LLM entirely for known patterns:

- If the prompt contains `lesson`, `oom`, `status=9`, `incident`, or `root cause`, the gate immediately returns `ACTION_AVAILABLE` with `rag_search`, `read_file`, and `grep_repo` as matched tools.
- Confirmation cues (`yes`, `confirm`, `go ahead`, `do it`, `proceed`, `stage it`) are detected when the previous assistant message offered a tool creation or mutation, enabling seamless multi-turn tool execution.

**Model discovery** (`_get_router_model`) queries `ROUTER_URL/models` at first call and caches the result, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

### Tool Registry (`tools/REGISTRY`)

The registry is a Python dict imported from `tools/__init__.py`. Each entry maps a tool name to metadata including `desc` (description string). The `_wiki_planner.py` module watches the `tools/` directory for changes and can trigger wiki regeneration when tools are added or modified.

### history_budget.py — Context Window Management

Manages the conversation history passed to the reasoning model, trimming older messages to stay within the model's token limit. This prevents context overflow when multi-turn sessions grow long.

---

## 3. Deployment & Wiring

### File Locations

All core files live under the lab-runner root:

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context budget |
| `runner.py` | Prompt dispatch |
| `config.py` | Shared config (`ROUTER_URL`) |
| `tools/__init__.py` | Tool registry |
| `tools/sync_rag.py` | RAG index sync |

### Watched Files for Wiki Planning

The `_wiki_planner.py` module monitors these files for changes and triggers documentation regeneration:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- The entire `tools/` directory

### Endpoint Configuration

The single shared endpoint is defined in `config.py` as `ROUTER_URL`. It must expose an OpenAI-compatible API with:

- **`/models`** — Returns available model IDs (used by `_get_router_model`).
- **`/chat/completions`** — Standard chat completion endpoint (used by both triage and capability gate).

Timeouts are tight: 2.0s for model discovery, 2.5s for triage completions. This ensures routing overhead stays minimal even when the inference server is under load.

### Data Flow Summary

```
User Prompt
  → router_triage.classify

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:05 AM EST.*
