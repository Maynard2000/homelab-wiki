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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, `service`, `node`) force CODE. Short prompts (≤ 4 words) with no known host or file target default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Hard fallback.** If the LLM call fails or times out (2.5 s), a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, `evaluate_capability_gate()` determines whether the prompt needs live cluster data or is purely conceptual. It produces a JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No tools needed |
| `intent` | `ACTION_AVAILABLE` | Tool match found |
| `intent` | `ACTION_MISSING` | No tool can help |
| `mutating` | `bool` | Write/deploy/delete flag |

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scorer: it extracts stemmed keywords from the prompt (weight 3 if in tool name, 2 if in description) and context (weight 1), then returns the top 8 matches from `REGISTRY`.

**Fast-path shortcuts** bypass the LLM entirely for known patterns — e.g., incident keywords (`oom`, `status=9`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected when the previous assistant message offered a tool execution.

The router model name is resolved dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` via SSH | Remote `run_ssh` to `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. All text passes through `redact_text()` before indexing.

**Incremental updates** use SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed; stale entries (deleted files) are removed. A `reset=True` flag forces a full rebuild.

The Qdrant endpoint is configured via `RAG_URL` in `config.py`. The sync tool resolves the RAG node's hostname from `inventory.json` for display purposes.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Config Key | Protocol |
|---------|-----------|----------|
| Router LLM | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant vector DB | `RAG_URL` | HTTP REST |
| OtterWiki | `WIKI_HOST` | SSH (remote) |

### Wiki Planner Watch List

The `_wiki_planner.py` module tracks file changes to trigger wiki regeneration. The `architecture/02-rag-and-triage.md` page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files flag the wiki page for re-synchronization.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (context trimming)
  → runner.py (dispatch to model or tool)
  → [optional] rag_search → Qdrant (via sync_rag.py index)
```

The entire Tier-0 pipeline runs on the 3B model, keeping VRAM free for larger reasoning models on the control plane node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt so the LLM answers from real data. |
| **TF-style scorer** | Term-Frequency scoring — counting keyword occurrences to rank relevance without a full embedding model. |
| **Qdrant** | An open-source vector database that stores document embeddings for similarity search. |
| **OpenAI-compatible** | An API that mimics OpenAI's `/chat/completions` and `/models` endpoints, allowing any conforming client to swap providers. |
| **Tier-0** | The first processing layer — lightweight routing/triage before heavier models engage. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:50 AM EST.*
