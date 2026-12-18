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

**Layer 1 — Explicit directives.** User-supplied `@` tags override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE. Short prompts (≤ 4 words) with no known targets default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, a final keyword sweep defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It uses a **structured JSON prompt** (`GATE_PROMPT`) that instructs the 3B model to return:

```json
{"intent": "REASONING|ACTION_AVAILABLE|ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

**Intent categories:**

- **REASONING** — Purely conceptual; no live data needed.
- **ACTION_AVAILABLE** — Requires scanning, auditing, or reading live state, and a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no tool can perform.

**Candidate matching** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed words from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 tools. This avoids expensive embeddings for routing.

**Hard-coded shortcuts** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected to handle multi-turn tool staging.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Content |
|--------|------|---------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.py` |
| OtterWiki | SSH → `WIKI_HOST` | `.md` files |

Incremental updates use **SHA-256 hash caching** (`~/.cache/raphael_rag_hashes.json`). Only files whose digest changed are re-indexed; stale entries are deleted. A `reset=True` flag forces a full rebuild. Sensitive content is redacted via `redact_text()` before indexing.

### _wiki_planner.py — Wiki Page Watcher

The wiki planner maps wiki slugs to source files and RAG queries. For this page (`architecture/02-rag-and-triage.md`), it watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`, pulling context from all six to keep documentation in sync with code.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP | OpenAI-compat 3B model |
| `RAG_URL` | HTTP | Qdrant vector DB |
| `WIKI_HOST` | SSH | OtterWiki repo access |

`ROUTER_URL` is configured in `config.py` and must expose `/models` and `/chat/completions`. `RAG_URL` points to the Qdrant instance; `sync_rag.py` posts to `{RAG_URL}/index`. `WIKI_HOST` is resolved via `inventory.json` for node labeling.

### File Dependencies

The pipeline's core files live under `RUNNER_DIR`:

- `config.py` — exports `ROUTER_URL`, `RAG_URL`, `WIKI_HOST`
- `router_triage.py` — tier classification
- `capability_gate.py` — intent evaluation + tool matching
- `history_budget.py` — context window management
- `runner.py` — final dispatch
- `tools/sync_rag.py` — RAG index sync
- `tools/REGISTRY` — tool definitions imported by capability gate

### Wiki Sync Integration

The `_wiki_planner.py` watcher triggers re-indexing when any watched file changes. The `sync_rag.py` tool is itself registered in the tool registry, allowing the assistant to invoke `sync_rag` as a tool call to refresh the index on demand.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — GPU memory. VRAM isolation means keeping small models on GPU while offloading larger ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers in real data. |
| **TF** | Term Frequency — a simple text-scoring method counting keyword occurrences. |
| **SHA-256** | Secure Hash Algorithm 256-bit — used here for file-change detection via content hashing. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **Tier-0** | The first processing layer — lightweight

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:30 AM EST.*
