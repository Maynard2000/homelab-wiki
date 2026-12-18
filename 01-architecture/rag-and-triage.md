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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call fails or times out (2.5 s), the script re-checks strategy triggers and defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines *what kind of action* is needed:

- **REASONING** — Purely conceptual; no live cluster data needed.
- **ACTION_AVAILABLE** — A tool in the registry can fulfill the request.
- **ACTION_MISSING** — The user asks for something no tool can do.

The gate also sets a **`mutating`** flag (true only for write, deploy, restart, delete, commit operations) to gate destructive actions behind confirmation.

**Candidate selection** uses `_top_candidates()`, a lightweight TF-style scorer that stems words from the prompt and context, matches them against tool names and descriptions in `REGISTRY`, and returns the top 8 candidates. These candidates plus the prompt are sent to the 3B model with a structured JSON output prompt (`GATE_PROMPT`), which returns intent, matched tools, mutating flag, and any missing capability description.

**Fast-path shortcuts** bypass the LLM entirely for known patterns — e.g., incident-related keywords (`lesson`, `oom`, `root cause`) immediately route to `rag_search`, `read_file`, and `grep_repo`.

### sync_rag.py — Vector Index Builder

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Content |
|--------|------|---------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `WIKI_HOST` via SSH | `.md` files from repo |

Incremental updates are tracked via SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed. Stale entries (files deleted since last sync) are detected and removed. A `reset=True` flag forces a full rebuild.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the tier, intent, and matched tools, then routes the prompt to the appropriate model endpoint or executes tool calls in a loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Endpoint | Role |
|---------|----------|------|
| Router (3B) | `ROUTER_URL` | OpenAI-compat API |
| Qdrant | `RAG_URL` | Vector store |
| OtterWiki | `WIKI_HOST` | SSH for wiki docs |

`ROUTER_URL` exposes `/models` (model discovery) and `/chat/completions` (inference). `RAG_URL` exposes `/index` for document upserts.

### Wiki Planner Integration

`_wiki_planner.py` defines which files to watch and which RAG queries to use for auto-generated documentation pages. The `architecture/02-rag-and-triage.md` page watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py` — any change triggers a regeneration cycle.

### File Watch List

The planner monitors these core files for drift:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

Changes to any of these trigger a wiki rebuild and RAG re-index, ensuring documentation stays in sync with code.

### Telemetry

`telemetry_payload.py` tags nodes with role badges (`CONTROL PLANE` for master, `WORKER` for others) and resolves hostnames from `inventory.json`, feeding into the RAG index for context-aware tool execution.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store before generating an answer, grounding responses in real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **TF-style scorer** | Term-frequency–style scoring — counting keyword matches to rank candidate tools without a full embedding model. |
| **Tier-0** | The first processing layer; lightweight routing/triage before heavier models engage. |
| **Mutating** | A flag indicating the user's request will *change* state (write, deploy, delete) vs. read-only queries. |
| **OpenAI

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:28 PM EST.*
