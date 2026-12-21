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

This script classifies every incoming prompt into one of three tiers using a **fast-path heuristic layer** before falling back to the 3B model:

**Fast-path rules (no [LLM](/06-learning/how-rag-works) call):**

- `@router` or `@3b` → **CHAT**
- `@14b` or `@tactician` → **CODE**
- `@32b`, `@35b`, `@strategist`, `@think`, or prompt ≥ 601 chars → **STRATEGY**
- Strategy trigger keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) → **STRATEGY**
- Short prompts (≤ 4 words) with no known target → **CHAT**
- Tool trigger keywords (`hardware`, `status`, `scan`, `check`, `rag`, `wiki`, `deploy`, `git`, `gpu`, etc.) → **CODE**

**LLM fallback:** If no heuristic matches, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0` using `qwen2.5-3b-instruct`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Final fallback:** If the LLM call fails or returns an unrecognised word, the script re-checks strategy triggers and defaults to **CODE**.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines *what kind of action* is needed:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Conceptual question, math, standalone coding — no live data needed |
| `ACTION_AVAILABLE` | Request needs live cluster/file/wiki data AND a matching tool exists |
| `ACTION_MISSING` | User commands an action no registered tool can perform |

The gate also sets a **`mutating`** boolean — `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate tool selection** (`_top_candidates`): The function tokenises the prompt and context, strips stop words, stems words to 5 characters, then scores every tool in `REGISTRY` by matching stems against tool names (weight 3) and descriptions (weight 2). The top 8 candidates are passed to the LLM for final intent classification via a structured JSON prompt.

**Hard-coded shortcuts:** Certain keyword patterns bypass the LLM entirely — e.g., prompts containing `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`, `proceed`) are detected to handle multi-turn tool execution flows.

**Model discovery:** `_get_router_model()` queries `ROUTER_URL/models` at first call and caches the model ID, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

### Tool Registry

Tools are registered in `tools/__init__.py` as a `REGISTRY` dict. Each entry carries a `desc` field used for candidate matching. The registry is watched by the wiki planner for documentation sync (`tools/03-tool-registry.md`).

### history_budget.py

Manages the conversation context window, trimming older messages to stay within the token budget of the target model. It is listed alongside `capability_gate.py` and `router_triage.py` in the wiki planner's watch set, ensuring documentation stays current.

---

## 3. Deployment & Wiring

### File Layout

All core files live under `RUNNER_DIR`:

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context window management |
| `runner.py` | Prompt dispatch & execution |
| `web.py` | Web interface layer |
| `tools/sync_rag.py` | RAG index sync to Qdrant |

### Wiki Planner Watch Paths

The `_wiki_planner.py` configuration defines which files trigger documentation regeneration:

- **Pipeline docs** watch: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- **Tool registry docs** watch: `tools/` directory (entire tree)

### Endpoint Configuration

The single config value `ROUTER_URL` (from `config.py`) points to the OpenAI-compatible inference server. Both triage and capability gate use:

- `GET /models` — model discovery
- `POST /chat/completions` — classification calls

Timeouts are tight: 2.0 s for model discovery, 2.5 s for triage inference, ensuring the routing layer adds minimal latency.

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `router_triage.py` assigns a tier (CHAT/CODE/STRATEGY).
3. `capability_gate.py` evaluates intent and selects candidate tools.
4. `history_budget.py` trims context to fit the target model's window.
5. `runner.py` dispatches to the appropriate model or executes matched tools.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping a small model resident so large models can load/unload without contention. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt for grounded answers. |
| **LLM** | Large Language Model — a neural network that generates text (e.g., Qwen, Llama). |
| **Tier-0** | The first processing stage; lightweight routing/triage before heavier models engage. |
| **REGISTRY** | A Python dict mapping tool names to metadata (description, handler). Used by the capability gate to find matching tools. |
| **Intent** | The classified purpose of a prompt: REASONING (no action), ACTION_AVAILABLE (

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:49 PM EST.*
