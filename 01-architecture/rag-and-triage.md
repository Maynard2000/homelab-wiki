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

This script classifies every incoming prompt into one of three tiers using a **fast-path → keyword → [LLM](/06-learning/how-rag-works) fallback** cascade:

**Fast-path (explicit directives):**

| Directive | Tier |
|-----------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Keyword heuristics:**

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **CHAT heuristic:** ≤ 4 words with no known host/file targets (`ai-master`, `z170n`, `agx-orin`, `pihole`, `.py`, `.yml`, etc.).
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, `list`, and more.

**LLM fallback:** If no heuristic fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. If the LLM call fails or times out (2.5 s), a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate determines **what kind of action** the prompt requires:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Conceptual question, math, or coding help — no live data needed |
| `ACTION_AVAILABLE` | Request needs live cluster/file/wiki data AND a matching tool exists |
| `ACTION_MISSING` | User commands an action no registered tool can perform |

The gate also returns a `mutating` boolean — set to `true` only when the user explicitly asks to **write, save, edit, restart, deploy, create, delete, or commit**.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scorer:

1. Tokenizes the prompt and prior context, stripping stop words and words < 3 chars.
2. Applies 5-char stemming for words ≥ 6 chars.
3. Scores each tool in `REGISTRY` by matching stems against the tool's `name` (weight 3) and `desc` (weight 2).
4. Returns the top **k = 8** candidates with descriptions truncated to 110 chars.

**Special-case shortcuts** bypass the LLM entirely:

- If `rag_search` is registered and the prompt contains `lesson`, `oom`, `status=9`, `incident`, or `root cause`, the gate immediately returns `ACTION_AVAILABLE` with tools `rag_search`, `read_file`, `grep_repo`.
- If `curate_wiki` is registered and wiki-related keywords are detected, a similar shortcut fires.
- **Create-tool flow:** The gate detects `create_cues` ("make a tool", "build a tool", etc.) and `confirm_cues` ("yes", "confirm", "go ahead") to manage a two-step tool-scaffolding workflow, checking `prev_assistant` text for phrases like `"via create_tool if you confirm"`.

The gate prompt (`GATE_PROMPT`) instructs the 3B model to output **strict JSON only**, keeping parsing deterministic.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token budget, preventing context overflow on larger reasoning models.

### Tool Registry (`tools/`)

The `REGISTRY` dict (imported from `tools/__init__.py`) maps tool names to metadata (`desc`, handler). Tools are watched by the wiki planner for auto-documentation. The registry is the single source of truth for what lab-runner can do — the capability gate, runner, and wiki planner all reference it.

---

## 3. Deployment & Wiring

### File Layout

All core modules live under `RUNNER_DIR`:

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context budget |
| `runner.py` | Prompt dispatch |
| `web.py` | Web interface |
| `tools/sync_rag.py` | RAG index sync |
| `tools/_wiki_planner.py` | Wiki page planner |

### Wiki Planner Watch Paths

The `_wiki_planner.py` configuration defines which files trigger wiki regeneration:

- **Core pipeline watch:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`.
- **Tool registry watch:** the entire `tools/` directory — any change regenerates the tool registry wiki page (`tools/03-tool-registry.md`).

### Router Endpoint

Both triage and capability gate call `ROUTER_URL` (defined in `config.py`). The endpoint must expose:

- `GET /models` — used by `_get_router_model()` to discover the active model ID (falls back to `qwen2.5-3b-instruct`).
- `POST /chat/completions` — OpenAI-compatible chat endpoint for both triage classification and gate intent evaluation.

Timeouts are tight: **2.0 s** for model discovery, **2.5 s** for triage inference. This ensures the routing layer adds minimal latency before the heavier reasoning model takes over.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping a small model loaded separately so it doesn't compete with larger models for GPU memory. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:11 PM EST.*
