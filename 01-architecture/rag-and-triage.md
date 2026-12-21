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

This script classifies prompts using a **multi-layer decision cascade**:

**Layer 1 — Explicit directives.** User-supplied `@` tags override all heuristics:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

**Layer 2 — Keyword triggers.** If no tag is present, the script scans for:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **CHAT heuristic:** Prompts ≤ 4 words with no known target hostnames or file extensions default to CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `node`, `gpu`, and more.

**Layer 3 — LLM fallback.** If keyword matching is inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier word. A final keyword-based fallback ensures a deterministic result even if the LLM call times out (2.5 s timeout).

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines **what the system should do**:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Conceptual question, math, standalone coding — no live data needed |
| `ACTION_AVAILABLE` | Request needs live cluster/repo/wiki data AND a matching tool exists |
| `ACTION_MISSING` | User commands an action no registered tool can perform |

The gate also sets a **`mutating`** flag — `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit. This flag gates downstream confirmation prompts.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring function:

1. Tokenize the prompt, removing stop words.
2. Score each tool in `REGISTRY` by stem-matching against the tool's name and description.
3. Name matches score 3×; description matches score 2×.
4. Return the top **k=8** candidates.

These candidates are injected into `GATE_PROMPT`, which asks the 3B model to return strict JSON with `intent`, `matched_tools`, `mutating`, and `missing_capability`.

**Special-case shortcuts** bypass the LLM entirely for known patterns — e.g., prompts containing `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`"yes"`, `"confirm"`, `"go ahead"`) are detected to handle multi-turn tool-creation flows.

### Tool Registry

The `REGISTRY` (imported from `tools/__init__.py`) is a dictionary mapping tool names to metadata (`desc`, handler function, etc.). Tools are watched by the wiki planner under `tools/` and synced into RAG documentation. Key tools include `rag_search`, `read_file`, `grep_repo`, `curate_wiki`, and `create_tool`.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token limit, ensuring the prompt + system message + history never exceeds the context window. It is watched alongside the core pipeline files.

---

## 3. Deployment & Wiring

### File Layout

All core files live under `RUNNER_DIR`:

| File | Role |
|------|------|
| `router_triage.py` | Tier classification |
| `capability_gate.py` | Intent + tool matching |
| `history_budget.py` | Context budget |
| `runner.py` | Prompt dispatch |
| `web.py` | Web UI / API layer |
| `tools/sync_rag.py` | RAG index sync |

### Wiki Planner Watch Paths

The `_wiki_planner.py` script monitors these files for changes and triggers documentation regeneration:

- **Pipeline watch:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- **Tool registry watch:** `tools/` directory

When any watched file changes, the planner regenerates the corresponding wiki page (e.g., `tools/03-tool-registry.md`) with updated tool tables and RAG queries.

### Configuration

The single critical config value is **`ROUTER_URL`** (from `config.py`), pointing to the OpenAI-compatible endpoint serving `qwen2.5-3b-instruct`. Both triage and capability gate call this URL. The gate auto-discovers the model name via `/models` with a 2-second timeout, falling back to the hardcoded default `qwen2.5-3b-instruct`.

### Timeouts & Resilience

| Call | Timeout | Fallback |
|------|---------|----------|
| Triage LLM call | 2.5 s | Keyword-based tier |
| Gate `/models` probe | 2.0 s | Hardcoded model name |

Both components degrade gracefully — if the 3B model is unreachable, keyword heuristics provide a deterministic classification.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping a small model loaded separately so large models can use full GPU memory when needed. |
| **RAG** | Retrieval-Augmented Generation — a technique where the system searches a vector database for relevant documents and injects them into the prompt, grounding the LLM's answer in real data. |
| **TF-style scoring**

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:54 AM EST.*
