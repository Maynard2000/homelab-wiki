# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the **Tier-0 intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **[VRAM](/glossary#vram) isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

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

**Layer 4 — Default.** If the LLM call fails or returns nothing useful, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON decision:

- **`REASONING`** — Purely conceptual; no live cluster data needed.
- **`ACTION_AVAILABLE`** — A tool in the registry can fulfill the request.
- **`ACTION_MISSING`** — No tool can perform the requested action.
- **`mutating`** — `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: prompt words are stemmed (first 5 chars for words ≥ 6 chars), stop words are removed, and each tool's name and description are scored. Current-prompt matches weigh 2–3×; context-only matches weigh 1×. The top 8 candidates are passed to the LLM.

**Hard-coded shortcuts** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`. Tool-creation flows (`create_tool`, `curate_wiki`) are detected via cue phrases in the prompt and prior assistant message.

The router model name is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Builder

The [RAG](/glossary#rag) sync tool rebuilds or incrementally updates a **[Qdrant](/glossary#qdrant)** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, repo at `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is redacted via `redact_text()` before indexing.

**Incremental updates** use a SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`). Only files whose digest changed are re-indexed; deleted files are detected by comparing previous vs. current key sets. A `reset=True` flag forces a full rebuild.

The index endpoint is `RAG_URL/index`. The wiki host is resolved from `config.WIKI_HOST` and documents are fetched via `run_ssh()`.

### history_budget.py

Referenced in the wiki planner's watch list and file set alongside `runner.py` and `web.py`. Its role is to manage conversation history length so the context window stays within the model's token limit.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible API (`/chat/completions`, `/models`) |
| `RAG_URL` | Qdrant vector DB (`/index` for sync) |
| `WIKI_HOST` | OtterWiki server (SSH for doc collection) |

All three are defined in `config.py`. The router endpoint serves the 3B model; the RAG URL points to the Qdrant instance.

### Wiki Planner Integration

`_wiki_planner.py` defines which source files feed each wiki page and which files trigger regeneration. The `architecture/02-rag-and-triage` page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files mark the page for re-generation. The planner also defines RAG queries (e.g., `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`) to pull relevant context during wiki generation.

### Data Flow Summary

```
User Prompt
  → router_triage.classify_tier()     [CHAT | CODE | STRATEGY]
  → capability_gate.evaluate()        [intent + matched_tools + mutating]
  → history_budget (trim context)
  → runner.py dispatch                [model or tool execution]
  → (optional) rag_search via Qdrant  [grounded answers from indexed docs]
```

The RAG index is updated independently via `sync_rag.run()`, which can be triggered manually or on a schedule. It collects docs from local repos and the remote OtterWiki, diffs against the hash cache, and pushes only changed documents to Qdrant.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:42 AM EST.*
