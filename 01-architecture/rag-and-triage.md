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

This script classifies prompts using a **multi-layer decision cascade** before ever calling the [LLM](/06-learning/how-rag-works):

1. **Explicit overrides** — `@router` / `@3b` → CHAT; `@14b` / `@tactician` → CODE; `@32b` / `@35b` / `@strategist` / `@think` → STRATEGY.
2. **Strategy triggers** — Keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt heuristic** — Prompts ≤ 4 words with no known target (hostnames, file extensions) default to CHAT.
4. **Tool triggers** — Keywords like `hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag` route to CODE.
5. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` with `max_tokens: 6`, `temperature: 0.0` for deterministic single-word classification.
6. **Final fallback** — If the LLM call fails, keyword matching on strategy triggers decides STRATEGY vs. CODE.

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

- **REASONING** — Purely conceptual questions needing no live cluster data, repo scan, or history lookup.
- **ACTION_AVAILABLE** — Request to scan, audit, inspect, or read live state **and** a matching tool exists in the registry.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Mutating flag** — Set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a stem-matching algorithm: it extracts meaningful words (≥3 chars, stop-word filtered) from the prompt and context, stems them to 5 characters, then scores each tool's name and description. Prompt-word matches score 3× (name) or 2× (description); context-word matches score 1×. The top 8 candidates are passed to the LLM.

**Fast-path shortcuts** — Before calling the LLM, the gate checks for:
- Incident keywords (`lesson`, `oom`, `incident`, `root cause`) → auto-matches `rag_search`, `read_file`, `grep_repo`.
- Wiki curation keywords → auto-matches `curate_wiki`.
- Tool creation confirmation flows (`"yes"`, `"confirm"`, `"go ahead"`) → matches `create_tool`.

**Model discovery** — `_get_router_model()` queries `ROUTER_URL/models` to detect the loaded model ID, falling back to `qwen2.5-3b-instruct`.

### Tool Registry

The `REGISTRY` (imported from `tools/__init__.py`) is a dictionary mapping tool names to metadata including `desc` (description). Tools cover SSH operations, Ansible playbooks, Docker management, wiki curation, RAG search, file operations, and hardware discovery. The `_wiki_planner.py` module watches `tools/` for changes and generates wiki documentation for the registry.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `/chat/completions` | POST | Tier triage + gate eval |
| `/models` | GET | Model ID discovery |

### Watched Files

The wiki planner monitors these files for changes and regenerates documentation:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`
- `tools/` (entire directory)

### Integration Flow

1. User prompt arrives at `runner.py`.
2. `classify_tier()` determines CHAT/CODE/STRATEGY.
3. `evaluate_capability_gate()` returns intent + matched tools.
4. If `ACTION_AVAILABLE`, the runner executes matched tools before composing the final response.
5. If `REASONING`, the prompt goes directly to the routed model.
6. `history_budget.py` trims conversation history to fit the context window.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU used to hold model weights during inference. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **LLM** | Large Language Model — the AI model performing text generation and reasoning. |
| **Tier-0** | The first processing layer; lightweight routing/triage before heavier models engage. |
| **REGISTRY** | The Python dictionary of all available tools and their metadata. |
| **Mutating** | A flag indicating the user wants to *change* state (write, deploy, restart) vs. read-only queries. |
| **Stem matching** | Truncating words to their first 5 characters to catch morphological variants (e.g., "deploy" → "deploy", "deploying" → "deploy"). |
| **OpenAI-compatible** | An API that mimics OpenAI's `/chat/completions` and `/models` endpoints, allowing any local model server to be used interchangeably. |
| **Qdrant** | A vector database used to store and search document embeddings for RAG. |
| **Intent** | The classified purpose of a prompt: REASONING (no tools needed), ACTION_AVAILABLE (tools

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:27 AM EST.*
