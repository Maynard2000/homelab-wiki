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

**Layer 1 — Explicit directives:** User-supplied `@`-mentions override all logic. `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters force STRATEGY.

**Layer 2 — Keyword triggers:** A `strat_triggers` tuple (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`) routes to STRATEGY. A `tool_triggers` tuple (`hardware`, `ram`, `status`, `health`, `scan`, `check`, `restart`, `deploy`, `git`, `wiki`, `rag`, `log`, etc.) routes to CODE.

**Layer 3 — Short-prompt heuristic:** If the prompt is ≤ 4 words and contains no `known_targets` (hostnames like `ai-master`, `z170n`, `agx-orin`, file extensions like `.py`, `.yml`), it's classified as CHAT.

**Layer 4 — LLM fallback:** The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword.

**Layer 5 — Default fallback:** If the LLM call fails, keyword triggers are re-checked; the default is CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **Tool Registry** (`REGISTRY` imported from `tools/`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name", ...],
  "mutating": true | false,
  "missing_capability": "description or null"
}
```

**Intent classification rules:**

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live cluster data, repo scan, files, wiki, memory, or history lookup.
- **ACTION_AVAILABLE** — Any request to scan, audit, check, verify, inspect, read, or list live state AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an external action or hardware control that no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Fast-path overrides** bypass the LLM for known patterns:
- Incident keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`.
- Wiki curation keywords auto-match `curate_wiki`.
- Tool creation cues (`make a tool`, `create a tool`, `scaffold a tool`) plus confirmation detection (`yes`, `confirm`, `go ahead`, `proceed`) enable staged tool scaffolding via `create_tool`.

### _top_candidates() — Lightweight Tool Pre-Selection

Before the LLM gate call, `_top_candidates()` performs a **stem-based keyword match** against all registered tools. It extracts meaningful words (≥ 3 chars, stop-word filtered) from the prompt and context, stems them to 5 characters, and scores each tool by name/description overlap. The top `k=8` candidates are passed to the gate prompt, keeping the LLM context small and focused.

### Tool Registry

The `REGISTRY` dict (imported from `tools/__init__.py`) maps tool names to metadata including `desc`. Tools are watched by the wiki planner under the `tools/` directory. The registry is the single source of truth for what capabilities the runner can invoke.

---

## 3. Deployment & Wiring

### File Layout

All core files live under `lab-runner/`:

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context window management |
| `runner.py` | Prompt dispatch |
| `web.py` | Web interface |
| `tools/sync_rag.py` | RAG index sync |
| `tools/_wiki_planner.py` | Wiki page planner |

### Wiki Planner Watch List

`_wiki_planner.py` defines a watch configuration that triggers wiki regeneration when key files change:

- **Watched files:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- **Tool registry slug:** `tools/03-tool-registry.md` watches the entire `tools/` directory and injects a live tool table via `_tool_table()`.

### Configuration

The `ROUTER_URL` is imported from `config.py` and must point to an OpenAI-compatible endpoint serving `qwen2.5-3b-instruct`. The gate auto-discovers the model name via `GET /models`, falling back to the hardcoded default.

### Network & Ports

The triage and gate calls use `urllib.request` with short timeouts (2.0–2.5 seconds), ensuring the routing layer never blocks the pipeline. No systemd units or Ansible playbooks are defined for these components — they are invoked in-process by `runner.py`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping a small model resident on GPU so large models can be loaded/unloaded without contention. |
| **Tier-0** | The first processing stage — lightweight routing/triage before any heavy model inference. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store (Qdrant) to ground LLM answers in real data. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:10 AM EST.*
