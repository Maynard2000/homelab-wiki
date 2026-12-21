# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **[Capability Gate](/06-learning/how-rag-works)** subsystem is the **[Tier-0](/glossary#tier-0) intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

**Stage 1 — Explicit directives.** User-supplied `@`-mentions override everything:

| Mention | Tier |
|---------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

**Stage 2 — Keyword heuristics.** If no explicit mention is found, the script checks:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **CHAT shortcut:** Prompts ≤ 4 words with no known target hostnames or file extensions default to CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `node`, `gpu`, `display`, `list`, and others.
- **STRATEGY by length:** Prompts ≥ 601 characters auto-escalate to STRATEGY.

**Stage 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. If the LLM call fails or times out (2.5 s), the script falls back to a final keyword check, defaulting to **CODE**.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster interaction. It produces a strict JSON object:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "short phrase or null"
}
```

**Intent classification rules:**

- **[REASONING](/glossary#reasoning)** — Purely conceptual questions, math, or standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — Any request to scan, audit, check, verify, inspect, read, or list live state **and** a tool in `CANDIDATE_TOOLS` matches.
- **[ACTION_MISSING](/glossary#action-missing)** — User commands an external action or hardware control that no registered tool can perform. Conversational statements are never classified as ACTION_MISSING.

**Mutating flag** is set to `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

#### Candidate Tool Selection (`_top_candidates`)

The function `_top_candidates` performs a lightweight **stem-based keyword match** against the `REGISTRY` dictionary (imported from `tools`). It:

1. Tokenizes the prompt and optional context, stripping stop words.
2. Stems words ≥ 6 characters to their first 5 characters.
3. Scores each tool by matching stems against the tool's `name` and `desc` fields (name matches score 3, description matches score 2).
4. Returns the top **k=8** candidates sorted by score.

This avoids embedding lookups for tool selection, keeping latency minimal.

#### Special-Case Shortcuts

The `evaluate_capability_gate` function includes several **hard-coded fast paths** before invoking the LLM:

- **Incident keywords** (`lesson`, `oom`, `status=9`, `incident`, `root cause`) auto-route to `rag_search`, `read_file`, and `grep_repo`.
- **Wiki curation keywords** trigger `curate_wiki` if registered.
- **Tool creation flows** detect phrases like `make a tool`, `create a tool`, `scaffold a tool` and route accordingly.
- **Confirmation detection** checks `prev_assistant` for phrases like `"via create_tool if you confirm"` or `"ready to execute this task. please confirm"` to handle multi-turn approval flows.

#### Router Model Discovery

`_get_router_model()` queries `ROUTER_URL/models` to discover the active model ID at runtime. It caches the result in `_ROUTER_MODEL` and falls back to `"qwen2.5-3b-instruct"` if the endpoint is unreachable.

### Tool Registry

The `REGISTRY` dictionary (from `tools/__init__.py`) maps tool names to metadata including `desc` (description), used by both candidate matching and the capability gate prompt. The `_wiki_planner.py` module watches the `tools/` directory and tracks files like `sync_rag.py`, `history_budget.py`, `web.py`, and `runner.py` for wiki generation.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` (from `config.py`) | OpenAI-compatible API for 3B model |
| `/chat/completions` | Triage + gate classification |
| `/models` | Runtime model discovery |

Both endpoints are served by the same inference backend (e.g., Ollama or vLLM hosting `qwen2.5-3b-instruct`).

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a watch list for the capability gate subsystem:

- **Watched files:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`.
- **Tool registry slug:** `tools/03-tool-registry.md` — watches the entire `tools/` directory and injects a complete tool table via `_tool_table()`.

### Timeouts & Resilience

| Operation | Timeout | Fallback |
|-----------|---------|----------|
| Triage LLM call | 2.5 s | Keyword-only classification |
| Model discovery | 2.0 s | Default to `qwen2

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:38 PM EST.*
