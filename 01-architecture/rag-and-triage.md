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

**Layer 1 — Explicit directives.** User-supplied `@`-prefixes override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword triggers.** A curated list of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `deploy`, `git`, `wiki`, `rag`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no rule fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster interaction. It uses a **structured JSON prompt** (`GATE_PROMPT`) that instructs the 3B model to return:

- **`intent`**: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools match), or `ACTION_MISSING` (no tool can fulfill).
- **`matched_tools`**: List of tool names from the registry.
- **`mutating`**: `true` only for write/edit/deploy/delete operations.
- **`missing_capability`**: Short phrase describing the gap.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring algorithm — no embeddings required. It tokenizes the prompt and prior context, strips stopwords, stems words to 5 characters, and scores each tool in `REGISTRY` by name/description overlap. The top 8 candidates are passed to the LLM for final classification.

**Hardcoded fast-paths** bypass the LLM for common patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-route to `rag_search`, `read_file`, `grep_repo`. Tool-creation confirmation flows (`"yes"`, `"confirm"`, `"stage it"`) are detected from `prev_assistant` context.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local rglob |
| lab-runner | `~/lab-runner` | Local rglob |
| OtterWiki | `WIKI_HOST` via SSH | Remote rglob |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. A **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`) enables incremental updates — only changed or new files are re-indexed. Deleted files are detected by comparing previous hashes against current state. All text passes through `redact_text()` before indexing to strip secrets.

The `RAG_URL` config variable points to the Qdrant instance. The `_rag_node_label()` helper resolves the hostname from `inventory.json` for display purposes.

### history_budget.py — Context Window Management

Referenced by `_wiki_planner.py` and the runner pipeline, this module ensures conversation history stays within the model's token budget. It is watched alongside `capability_gate.py`, `router_triage.py`, `web.py`, and `runner.py` for wiki regeneration triggers.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search & indexing |
| `WIKI_HOST` | SSH | OtterWiki doc retrieval |

### Wiki Planner Watch List

The `_wiki_planner.py` module defines file-watch groups that trigger wiki page regeneration. The **Tier-0 architecture page** (`architecture/02-rag-and-triage.md`) watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files mark the wiki page as stale, prompting a rebuild with fresh source context.

### Telemetry

The `telemetry_payload.py` module tags nodes with `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — providing operational visibility into which tier each host serves.

### Execution Flow Summary

```
User Prompt
  → router_triage.classify_tier()     [CHAT / CODE / STRATEGY]
  → capability_gate.evaluate()        [intent + matched_tools]
  → history_budget (trim context)
  → runner.py dispatch               [model or tool execution]
  → sync_rag (background index sync)
```

The entire Tier-0 layer runs on the 3B model, keeping VRAM free for larger models on the reasoning tier. The RAG pipeline runs independently, syncing documentation changes into Qdrant for retrieval-augmented generation during CODE and STRATEGY tasks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The lightweight routing/triage layer using a small (3B) model before heavier models engage |
| **VRAM** | Video RAM — GPU memory; "VRAM isolation" means keeping the router model on separate memory from large models |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers |
|

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:52 AM EST.*
