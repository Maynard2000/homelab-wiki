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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything:

- `@router` or `@3b` → **CHAT**
- `@14b` or `@tactician` → **CODE**
- `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 chars → **STRATEGY**

**Layer 2 — Keyword triggers.** Hard-coded trigger lists catch common patterns before any model call:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`
- **CHAT heuristic:** ≤ 4 words with no known host/file targets → CHAT
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, etc.

**Layer 3 — Model fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words.

**Layer 4 — Default.** If the model call fails or returns nothing parseable, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines **what the prompt actually needs**:

**Intent classification** (via the same 3B model):

| Intent | Meaning |
|--------|---------|
| `REASONING` | Pure conceptual/math/coding — no live data needed |
| `ACTION_AVAILABLE` | Needs live cluster/file/wiki data AND a matching tool exists |
| `ACTION_MISSING` | User wants an action no registered tool can perform |

**Candidate tool selection** (`_top_candidates`): A lightweight TF-style scorer extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context words (weight 1). The top 8 tools from `REGISTRY` are returned as candidates.

**Mutation flag:** The gate sets `mutating: true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit — providing a safety boundary before destructive operations.

**Special-case overrides:** Hard-coded rules fire before the model call — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` automatically route to `rag_search`, `read_file`, and `grep_repo`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` via SSH | Remote `run_ssh` to `/opt/otterwiki/app-data/repository` |

**Incremental updates:** SHA-256 hashes (first 16 chars) of each document are cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed. Deleted files are detected by comparing previous vs. current hash keys.

**Filtering:** Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are excluded. All text passes through `redact_text()` before indexing.

### _wiki_planner.py — Watch & Regeneration

The wiki planner maps wiki slugs to source files and watch lists. For the `architecture/02-rag-and-triage` slug, it watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py` — triggering regeneration when any of these change.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible 3B model (triage + gate) |
| `RAG_URL` | Qdrant vector DB (`/index` endpoint) |
| `WIKI_HOST` | OtterWiki SSH target for doc collection |

All three are defined in `config.py` and consumed by their respective modules.

### Data Flow

```
User Prompt
  → router_triage.classify_tier()     [CHAT | CODE | STRATEGY]
  → capability_gate.evaluate_capability_gate()
      → _top_candidates()             [tool shortlist from REGISTRY]
      → 3B model intent classification
      → returns {intent, matched_tools, mutating}
  → history_budget.py                 [trim context to token limit]
  → runner.py                         [dispatch to model or tool]
```

### RAG Sync Execution

`sync_rag.run(reset=False)` is invoked as a tool call. It:

1. Collects docs from all three sources (local + SSH).
2. Compares SHA-256 digests against the hash cache.
3. Sends changed docs to `RAG_URL/index` for embedding and upsert.
4. Removes stale entries for deleted files.
5. Writes updated hash cache to disk.

### Wiki Regeneration

The `_wiki_planner.py` configuration drives automated wiki page regeneration. When watched files change, the planner triggers a rebuild using the relevant source files and a RAG query for context retrieval.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:44 AM EST.*
