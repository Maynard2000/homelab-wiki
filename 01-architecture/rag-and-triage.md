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

This script classifies every incoming prompt into one of three tiers using a **fast-path → [LLM](/06-learning/how-rag-works) fallback** strategy:

**Fast-path rules (no LLM call):**

| Trigger | Tier |
|---------|------|
| `@router`, `@3b` in prompt | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think`, or prompt ≥ 601 chars | STRATEGY |
| ≤ 4 words with no known target keywords | CHAT |
| Strategy triggers: `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` | STRATEGY |
| Tool triggers: `hardware`, `ram`, `status`, `scan`, `check`, `restart`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc. | CODE |

**LLM fallback:** If no fast-path rule fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for the first matching tier word. If the LLM call fails, a final keyword-based fallback defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines **what kind of action** is needed:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Pure conceptual, math, or standalone coding — no live data needed |
| `ACTION_AVAILABLE` | User wants to scan/audit/check live state AND a matching tool exists |
| `ACTION_MISSING` | User commands an action no registered tool can perform |

The gate also returns a `mutating` boolean (true only for explicit write/edit/restart/deploy/create/delete/commit requests) and a `missing_capability` phrase when no tool matches.

**Candidate selection** uses `_top_candidates()`, a lightweight TF-style scorer that:
- Extracts stemmed words (≥ 3 chars, stop-word filtered) from the prompt and prior context.
- Scores each tool in `REGISTRY` by name-match (×3) and description-match (×2).
- Returns the top **k=8** candidates with truncated descriptions (110 chars).

**Special-case shortcuts** bypass the LLM entirely:
- Incident keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) → auto-match `rag_search`, `read_file`, `grep_repo`.
- Wiki curation keywords → auto-match `curate_wiki`.
- Tool creation cues (`make a tool`, `scaffold a tool`) or confirmation phrases (`yes`, `confirm`, `go ahead`) are detected from the previous assistant message.

The LLM call uses the same `GATE_PROMPT` system instruction and outputs strict JSON.

### Tool Registry (`tools/`)

The `REGISTRY` dict (imported from `tools/__init__.py`) maps tool names to metadata (`desc`, handler). Tools cover SSH operations, Ansible playbooks, Docker management, wiki curation, RAG search, file reading, repo grep, and hardware discovery. The `_wiki_planner.py` module generates wiki content pages and tracks which source files to watch for updates.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token limit, ensuring the prompt + system message + history stays within bounds before dispatch to the reasoning model.

---

## 3. Deployment & Wiring

### File Watch List

The wiki planner tracks these files for change detection and [RAG](/06-learning/how-rag-works) re-sync:

| Watched File | Role |
|-------------|------|
| `capability_gate.py` | Intent classification |
| `router_triage.py` | Tier routing |
| `history_budget.py` | Context trimming |
| `web.py` | Web interface |
| `runner.py` | Model dispatch |
| `sync_rag.py` | RAG index sync |
| `tools/` (directory) | Tool registry |

### Configuration

- **`ROUTER_URL`** — imported from `config.py`; points to the OpenAI-compatible endpoint serving `qwen2.5-3b-instruct`.
- **`REGISTRY`** — imported from `tools/__init__.py`; the authoritative tool map.
- **Timeouts** — triage LLM call: 2.5 s; model discovery (`/models`): 2.0 s.

### Model Discovery

`_get_router_model()` queries `ROUTER_URL/models` at first call, caches the model ID, and falls back to `qwen2.5-3b-instruct` on failure. This avoids hardcoding the model name if the serving layer changes.

### RAG Sync

`sync_rag.py` indexes wiki pages, repo files, and documentation into Qdrant. The `_wiki_planner.py` defines page slugs (e.g., `tools/03-tool-registry.md`, `runbooks/04-operations-and-roadmap.md`) with associated `rag_query` strings and file lists, enabling targeted re-indexing when source files change.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU used to hold model weights during inference. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt for grounded answers. |
| **TF** | Term Frequency — a simple scoring method counting how often keywords appear in a text. |
| **LLM** | Large Language Model — a neural network that generates text (e.g., Qwen, Llama). |
| **Tier-0** | The first processing stage; lightweight routing/triage before heavier models engage. |
| **CHAT / CODE / STRATEGY** | Three complexity tiers: casual conversation, single-file operations, or multi-file architecture work. |
| **REASONING / ACTION_AVAILABLE / ACTION_MISSING** | Three intent classes: no tools needed

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:33 PM EST.*
