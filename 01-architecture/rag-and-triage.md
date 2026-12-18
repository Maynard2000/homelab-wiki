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

**Layer 1 — Explicit directives.** User-supplied `@`-tags override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A curated list of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-oriented keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) route to CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns a single word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or times out (2.5 s), a final keyword check applies; the fallback default is CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines *what kind of action* is needed:

- **REASONING** — Purely conceptual questions needing no live cluster data.
- **ACTION_AVAILABLE** — A tool in the registry can fulfill the request.
- **ACTION_MISSING** — No registered tool can perform the requested action.

The gate also sets a **`mutating`** flag (`true` only for write, save, edit, restart, deploy, create, delete, or commit intents) to gate destructive operations behind confirmation.

**Candidate selection** uses a lightweight TF-style scoring function (`_top_candidates`): it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and prior context (weight 1), then returns the top 8 tools from `REGISTRY`.

**Hard-coded fast paths** exist for common patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately match `rag_search`, `read_file`, and `grep_repo` without an LLM call. Confirmation cues (`yes`, `confirm`, `go ahead`, `proceed`) are detected to handle multi-turn tool staging flows.

The gate queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct` if unreachable.

### sync_rag.py — Vector Index Builder

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is redacted via `redact_text()` before indexing.

**Incremental updates** use a SHA-256 hash cache stored at `~/.cache/raphael_rag_hashes.json`. On each run, only files whose digest changed are re-indexed; stale entries (files deleted since last sync) are removed from Qdrant. A `reset=True` flag forces a full rebuild.

The RAG endpoint is configured via `RAG_URL` in `config.py`, with the index endpoint at `{RAG_URL}/index`.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token budget, ensuring the runner never exceeds context limits. It is watched by `_wiki_planner.py` alongside the other core pipeline files.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Endpoint | Protocol |
|---------|----------|----------|
| Router (3B) | `ROUTER_URL` (`/chat/completions`, `/models`) | OpenAI-compat HTTP |
| Qdrant RAG | `RAG_URL` (`/index`) | HTTP |
| OtterWiki | `WIKI_HOST` (SSH) | SSH + Python |

All endpoints are defined in `config.py` and consumed by the respective modules.

### Wiki Planner Watch List

`_wiki_planner.py` monitors the following files for changes and triggers wiki regeneration:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `tools/sync_rag.py`
- `tools/` directory (for registry changes)

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (trim context)
  → runner.py (dispatch to model or tool)
  → [optional] rag_search → Qdrant (via sync_rag.py index)
```

The entire Tier-0 pipeline runs on the control plane node. The 3B router model is loaded once and shared across triage and gate evaluations, keeping VRAM footprint minimal while the larger reasoning models remain available for substantive work.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping the routing model small so it doesn't compete with larger models for GPU memory. |
| **RAG** | Retrieval-Augmented Generation — a technique where the model retrieves relevant documents from a vector store before answering, grounding

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:00 AM EST.*
