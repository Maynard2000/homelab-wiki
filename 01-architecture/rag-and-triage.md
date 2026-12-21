# Capability Gate, Context Budget & Tool Registry

## 1. Purpose & Architecture

The **[Capability Gate](/glossary#capability-gate)** subsystem is the **[Tier-0](/glossary#tier-0) intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

This script classifies every incoming prompt into one of three tiers using a **fast-path + [LLM](/06-learning/how-rag-works) fallback** strategy:

**Fast-path rules (no LLM call):**

- **Explicit model tags**: `@router` / `@3b` → CHAT; `@14b` / `@tactician` → CODE; `@32b` / `@35b` / `@strategist` / `@think` → STRATEGY.
- **Length heuristic**: prompts ≥ 601 characters auto-escalate to STRATEGY.
- **Strategy triggers**: keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
- **Short-chat heuristic**: ≤ 4 words with no known target hostnames or file extensions → CHAT.
- **Tool triggers**: keywords like `hardware`, `status`, `scan`, `check`, `rag`, `wiki`, `deploy`, `git`, `gpu` → CODE.

**LLM fallback**: If no fast-path rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On failure, a final keyword-based fallback defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate performs three jobs:

1. **Candidate tool selection** (`_top_candidates`): A stem-based scoring algorithm matches prompt words against the `REGISTRY` dictionary (tool name + description). Current-prompt stems score 3× if found in the tool name, 2× in the description; context stems score 1×. The top 8 candidates are returned.

2. **Intent classification** (`evaluate_capability_gate`): A structured JSON prompt (`GATE_PROMPT`) is sent to the router model. The model returns:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true/false,
  "missing_capability": "short phrase or null"
}
```

3. **Hard-coded overrides**: Certain patterns bypass the LLM entirely — e.g., incident-related keywords (`lesson`, `oom`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected when the previous assistant message offered a tool creation or mutation.

**Mutating flag**: Set to `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit — providing a safety boundary before destructive operations.

### Tool Registry (`tools/REGISTRY`)

The registry is a Python dictionary imported from `tools/__init__.py`. Each entry maps a tool name to metadata including a `desc` field used for candidate matching. Tools cover SSH execution, Ansible playbooks, Docker operations, wiki curation, file reading, repo grep, RAG search, and more.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token budget, ensuring the prompt + history + system message stays under the context limit without silently dropping critical information.

---

## 3. Deployment & Wiring

### File Watch List

The `_wiki_planner.py` module defines a file-watch list for the capability gate subsystem:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

Changes to any of these files trigger a wiki regeneration cycle, keeping documentation in sync with code.

### Key Configuration

| Setting | Source | Notes |
|---------|--------|-------|
| `ROUTER_URL` | `config.py` | OpenAI-compatible endpoint |
| Router model | `/models` API | Falls back to `qwen2.5-3b-instruct` |
| Triage timeout | 2.5s | LLM fallback call |
| Gate timeout | 2.0s | Model discovery call |
| Max candidates | 8 | Top-k tool matches |

### Pipeline Flow

```
User Prompt
  → router_triage.classify_tier()     # CHAT / CODE / STRATEGY
  → capability_gate.evaluate_capability_gate()  # intent + tools
  → history_budget (trim context)
  → runner.py (dispatch to model/tool)
```

The triage tier determines **which model** handles the request. The capability gate determines **which tools** (if any) are invoked. The history budget ensures the assembled prompt fits the context window. Together, these three modules form the intelligent dispatch layer that keeps the homelab's AI assistant responsive, grounded, and safe.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping a small model loaded so large models don't need to stay resident. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt so the LLM answers from real data, not just training memory. |
| **LLM** | Large Language Model — the AI model that generates text responses. |
| **API** | Application Programming Interface — a way for one program to call another over the network. |
| **JSON** | JavaScript Object Notation — a lightweight text format for structured data. |
| **Tier-0** | The first processing stage; the "front door" that decides where a request goes. |
| **Intent** | What the user *wants to happen* — reasoning only, action with tools available, or action with no matching tool. |
| **Mutating** | A flag indicating the request will *change* something (write, delete, restart) rather than just read or answer. |
| **Stem** | A shortened word fragment (first 5 chars) used for fuzzy keyword matching without requiring exact words. |
| **REGISTRY** | The Python dictionary that maps every available tool name to its

---
*Curated by Raphael from Git + RAG on 2026-12-21 05:21 PM EST.*
