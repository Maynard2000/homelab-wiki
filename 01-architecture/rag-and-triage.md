# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the **Tier-0 intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **VRAM isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

## 2. Configuration & Components

### router_triage.py — Tier Classification

This script classifies prompts using a **multi-layer decision cascade**:

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A curated list of strategy triggers (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Tool-related triggers (`hardware`, `status`, `scan`, `deploy`, `git`, `rag`, `wiki`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or returns an unrecognised word, the script falls back to keyword matching and defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt needs live cluster data or tool execution. It uses a **structured JSON prompt** (`GATE_PROMPT`) that instructs the 3B model to return:

```json
{"intent": "REASONING|ACTION_AVAILABLE|ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

**Intent categories:**

- **REASONING** — Purely conceptual; no live data needed.
- **ACTION_AVAILABLE** — Requires scanning, auditing, or reading live state, and a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User requests an action no registered tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The function `_top_candidates()` performs a lightweight **stem-based keyword match** against the tool registry (`REGISTRY`), scoring each tool by name/description overlap with the prompt and prior context. It returns up to 8 candidates ranked by relevance.

**Hard-coded shortcuts** bypass the LLM for known patterns: prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `proceed`) are detected against the previous assistant message to handle multi-turn tool staging.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is hashed (SHA-256, first 16 chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries are deleted. All text passes through `redact_text()` before indexing to strip secrets.

The index endpoint is `RAG_URL/index`. The wiki host is resolved via `inventory.json` for human-readable labelling.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the tier, intent, and matched tools, then routes the prompt to the appropriate model endpoint or executes tool calls in a loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible 3B model server |
| `RAG_URL` | Qdrant vector DB (`/index` for sync) |
| `WIKI_HOST` | OtterWiki node (SSH for doc collection) |

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for automated wiki regeneration. Key watched files include `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. When any watched file changes, the corresponding wiki page is flagged for re-generation with updated RAG queries and source file context.

### Telemetry

`telemetry_payload.py` tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — derived from `inventory.json`. This badge flows through the pipeline for audit and monitoring.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector database and injecting them into the prompt so the model answers from real data, not just training. |
| **Qdrant** | An open-source vector database that stores document embeddings and performs similarity search. |
| **Tier-0** | The first processing stage — lightweight routing/triage before any heavy model runs. |
| **3B / 14B / 32B** | Model parameter counts (3 billion, 14 billion, 32 billion). Smaller = faster but less capable. |
| **REG

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:28 PM EST.*
