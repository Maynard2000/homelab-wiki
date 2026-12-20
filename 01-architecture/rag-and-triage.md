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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words.

**Layer 4 — Hard fallback.** If the LLM call fails, strategy triggers are re-checked; otherwise the prompt defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt needs live cluster data or external tools. It uses a **structured JSON prompt** (`GATE_PROMPT`) that instructs the 3B model to return:

- **`intent`**: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tool exists), or `ACTION_MISSING` (no tool can fulfill).
- **`matched_tools`**: List of tool names from the registry.
- **`mutating`**: `true` only if the user explicitly asks to write, deploy, restart, delete, or commit.
- **`missing_capability`**: Short phrase describing what's unavailable.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring approach: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and prior context (weight 1), then returns the top 8 tools from `REGISTRY`.

**Hardcoded fast-paths** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately match `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `proceed`) are detected to handle multi-turn tool approval flows.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Incremental updates use a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`) — only files whose content digest changed are re-indexed. Deleted files are detected by comparing current keys against previous hashes. All text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list and file set, `history_budget.py` ensures conversation history stays within the model's token limit before dispatch. It works alongside `runner.py` to trim or summarize prior turns.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible API for 3B triage/gate model |
| `RAG_URL` | Qdrant vector DB (`/index` endpoint for sync) |
| `WIKI_HOST` | OtterWiki node (SSH for doc collection) |

All three are defined in `config.py` and consumed by the respective modules.

### Wiki Planner Integration

The `_wiki_planner.py` module defines a structured page map. The architecture page (`architecture/02-rag-and-triage.md`) watches all core pipeline files: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. Changes to any of these trigger a wiki regeneration cycle with the RAG query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`.

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing runtime visibility into which tier-0 components are active.

### Operational Notes

- The triage LLM call has a **2.5-second timeout**; the capability gate model discovery has a **2.0-second timeout**. Both fall back gracefully.
- `sync_rag` uses SSH with a **12-second timeout** (4-second connect) to pull wiki docs, tagged `rag_wiki` for audit spooling.
- The `_ROUTER_MODEL` is cached globally after first discovery to avoid repeated `/models` calls.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU. VRAM isolation means keeping small models on GPU while offloading or swapping larger ones. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt so the LLM answers from real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **TF-style

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:59 AM EST.*
