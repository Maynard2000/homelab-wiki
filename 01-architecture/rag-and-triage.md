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

This script classifies prompts using a **multi-layer decision cascade**:

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all heuristics:

| Mention | Tier |
|---------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

**Layer 2 — Keyword triggers.** If no explicit mention is found, the prompt is scanned against two trigger lists:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and more.

**Layer 3 — Length heuristic.** Prompts ≥ 601 characters are automatically escalated to STRATEGY.

**Layer 4 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns a single word: CHAT, CODE, or STRATEGY.

**Layer 5 — Default fallback.** If the [LLM](/06-learning/how-rag-works) call fails or times out (2.5 s), the script falls back to a final keyword check; anything unmatched defaults to **CODE**.

### capability_gate.py — Intent & Tool Matching

After triage selects a model tier, the capability gate determines *what kind of action* is needed. It produces a strict JSON object:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "short phrase or null"
}
```

**Intent classification rules:**

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — Any request to scan, audit, check, verify, inspect, read, or list live state **and** a matching tool exists in the registry.
- **ACTION_MISSING** — User commands an external action or hardware control that no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit — providing a safety gate before destructive operations.

### Tool Candidate Selection (`_top_candidates`)

The `_top_candidates()` function performs a lightweight TF-style scoring against the `REGISTRY` dictionary:

1. Tokenizes the prompt and optional context, removing stop words.
2. Stems words ≥ 6 characters to their first 5 characters for fuzzy matching.
3. Scores each tool's `name` and `desc` fields: name matches score 3, description matches score 2, context-only matches score 1.
4. Returns the top **k = 8** candidates sorted by score.

This avoids expensive embedding lookups for tool selection while still surfacing relevant tools.

### Special-Case Shortcuts

`evaluate_capability_gate()` includes hardcoded fast-paths before the LLM call:

- If the prompt contains `lesson`, `oom`, `incident`, or `root cause`, it auto-matches `rag_search`, `read_file`, and `grep_repo`.
- If the previous assistant message offered tool creation (`"via create_tool if you confirm"`), confirmation words like `yes`, `confirm`, `go ahead` trigger the create flow.

### Model Discovery

`_get_router_model()` queries `ROUTER_URL/models` at first call and caches the result. It handles both OpenAI-style (`models`) and llama.cpp-style (`data`) response formats, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

---

## 3. Deployment & Wiring

### File Locations

All core files live under `RUNNER_DIR`:

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context window management |
| `runner.py` | Prompt dispatch |
| `web.py` | Web interface |
| `tools/sync_rag.py` | RAG index sync |

### Wiki Planner Watch Paths

The `_wiki_planner.py` module declares **watch lists** for change detection. When any file in these lists changes, the corresponding wiki page is flagged for regeneration:

- **Capability Gate page** watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`.
- **Tool Registry page** watches: the entire `tools/` directory.

### Configuration

The single critical config value is `ROUTER_URL` (imported from `config.py`), which points to the OpenAI-compatible inference endpoint serving `qwen2.5-3b-instruct`. Both triage and capability gate hit this same endpoint, keeping VRAM footprint minimal.

### Tool Registry

The `REGISTRY` dictionary (imported from `tools/__init__.py`) maps tool names to metadata dicts containing at minimum a `desc` field. Tools are referenced by name in `matched_tools` arrays and executed by `runner.py` after capability gate approval.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping a small model resident so large models can load/unload without contention. |
| **Tier-0** | The first processing stage; lightweight routing/triage before any heavy model is invoked. |
| **RAG** | Retrieval-Augmented

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:08 AM EST.*
