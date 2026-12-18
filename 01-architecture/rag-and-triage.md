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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) escalate to STRATEGY. Tool keywords (`hardware`, `ram`, `status`, `scan`, `check`, `deploy`, `git`, `gpu`, `wiki`, `rag`, `restart`, etc.) route to CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or times out (2.5 s), the script falls back to keyword matching and defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines *what kind of action* is needed:

- **REASONING** — Purely conceptual questions needing no live cluster data.
- **ACTION_AVAILABLE** — A tool in the registry can fulfill the request.
- **ACTION_MISSING** — No registered tool can perform the requested action.

The gate also sets a **`mutating`** flag (`true` only for explicit write/edit/deploy/delete/commit requests) and identifies `missing_capability` when no tool matches.

**Candidate selection** uses a lightweight TF-style scorer (`_top_candidates`). It tokenizes the prompt and prior context, strips stop words, stems long tokens to 5 characters, then scores every tool in `REGISTRY` by matching stems against tool name and description. The top 8 candidates are passed to the 3B model with a structured JSON prompt requesting `{intent, matched_tools, mutating, missing_capability}`.

**Hard-coded fast paths** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately match `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected to handle multi-turn tool staging workflows.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is redacted via `redact_text()` before indexing.

**Incremental updates** are tracked with SHA-256 hashes stored in `~/.cache/raphael_rag_hashes.json`. On each run, only changed or new files are re-indexed; stale entries (files deleted since last sync) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

The index endpoint is derived from `RAG_URL` (config value) as `{RAG_URL}/index`. The `_rag_node_label()` helper resolves the RAG host's IP back to a human-readable `hostname (IP)` pair using `inventory.json`.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list and file inventory, `history_budget.py` ensures the conversation history sent to the model stays within token limits. It is imported alongside `runner.py` and `web.py` as a core pipeline module.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible 3B model server |
| `RAG_URL` | Qdrant vector DB instance |
| `WIKI_HOST` | OtterWiki node (SSH access) |

All three are defined in `config.py` and consumed by the pipeline scripts.

### Wiki Planner Integration

The `_wiki_planner.py` module defines a page spec for this subsystem (`architecture/02-rag-and-triage.md`) with:

- **Watched files:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- **Source files:** the same set plus `tools/sync_rag.py`
- **RAG query:** `capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings`

This ensures the wiki page is automatically regenerated when any pipeline component changes.

### Telemetry

The `telemetry_payload.py` module tags the master node with a `CONTROL PLANE` role badge, distinguishing it from worker nodes — reinforcing the asymmetric architecture where Tier-0 routing runs exclusively on the control plane.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The first processing layer; lightweight routing/triage before heavier models engage. |
| **VRAM** | Video RAM — GPU memory. VRAM isolation means keeping small models on GPU while offloading or queuing larger ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **TF-style scorer** | A term-frequency–like scoring method; counts keyword matches without full TF-IDF normalization. |
| **SHA-256** | Secure Hash Algorithm 2

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:44 PM EST.*
