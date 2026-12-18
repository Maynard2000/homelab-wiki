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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also force STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) escalate to STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `gpu`, etc.) route to CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or times out (2.5 s), the script falls back to a final keyword check, defaulting to CODE.

### capability_gate.py — Intent & Tool Matching

Once triage selects a tier, the capability gate determines **what the system should do**:

- **`REASONING`** — Purely conceptual questions needing no live cluster data.
- **`ACTION_AVAILABLE`** — The user requests a live action (scan, audit, check, deploy) and a matching tool exists in `REGISTRY`.
- **`ACTION_MISSING`** — The user commands an action no registered tool can perform.

The gate also sets a **`mutating`** flag (true only for explicit write/save/edit/restart/deploy/create/delete/commit requests) and identifies `missing_capability` when no tool matches.

**Candidate selection** uses a lightweight TF-style scorer (`_top_candidates`): it tokenizes the prompt and prior context, strips stop words, stems words to 5 characters, and scores each tool in `REGISTRY` by name/description overlap. The top 8 candidates are passed to the 3B model with a structured JSON prompt (`GATE_PROMPT`) that enforces strict output format.

**Fast-path overrides** bypass the LLM entirely for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately match `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected when the previous assistant message offered a tool creation or mutation.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is **redacted** via `redact_text()` before indexing.

Incremental sync uses a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`). Only files whose content hash changed since the last run are re-indexed. Deleted files are detected by comparing current keys against cached keys and removed from the index. A `reset=True` flag forces a full rebuild.

The index endpoint is derived from `RAG_URL` (configured in `config.py`), and the wiki host is resolved from `WIKI_HOST`. The `_rag_node_label()` helper maps the RAG URL hostname back to a human-readable `hostname (IP)` pair using `inventory.json`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Purpose |
|----------|---------|
| `ROUTER_URL` | OpenAI-compatible 3B model (triage + gate) |
| `RAG_URL` | Qdrant vector DB (index + search) |
| `WIKI_HOST` | OtterWiki server (SSH for doc collection) |

All three are defined in `config.py` and consumed by the respective modules.

### Wiki Planner Watch Paths

The `_wiki_planner.py` module defines **watch lists** that trigger wiki page regeneration when source files change. The `architecture/02-rag-and-triage.md` page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files mark the wiki page as stale, prompting a re-sync.

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `router_triage.classify_tier()` selects CHAT / CODE / STRATEGY.
3. `capability_gate.evaluate_capability_gate()` determines intent and matched tools.
4. If `ACTION_AVAILABLE`, the runner invokes the matched tool(s) from `REGISTRY`.
5. If `REASONING`, the prompt is forwarded to the tier-appropriate model.
6. `history_budget.py` trims conversation history to fit the context window before dispatch.
7. `sync_rag.py` runs independently (manually or on schedule) to keep the Qdrant index current.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — GPU memory. VRAM isolation means keeping small models on GPU while larger models load only when needed. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **TF** | Term Frequency — a simple scoring

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:02 PM EST.*
