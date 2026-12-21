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

| Mention | Tier |
|---------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

**Layer 2 — Length heuristic.** Prompts ≥ 601 characters auto-escalate to STRATEGY.

**Layer 3 — Keyword triggers.** Two trigger lists are checked:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others → CODE.

**Layer 4 — LLM fallback.** If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

**Layer 5 — Default fallback.** If the LLM call fails, the script re-checks strategy triggers; otherwise it defaults to CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and classifies intent into one of three states:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Conceptual question; no live data needed |
| `ACTION_AVAILABLE` | Needs live data; matching tool exists |
| `ACTION_MISSING` | Needs action; no tool can perform it |

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring approach: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and prior context (weight 1), then returns the top 8 tools.

**Special-case fast paths** bypass the LLM entirely:

- If `rag_search` is registered and the prompt contains `lesson`, `oom`, `incident`, or `root cause`, it immediately returns `ACTION_AVAILABLE` with `rag_search`, `read_file`, and `grep_repo`.
- If `curate_wiki` is registered and wiki-related keywords match, it routes accordingly.
- Tool creation cues (`make a tool`, `create a tool`, `scaffold a tool`) and confirmation cues (`yes`, `confirm`, `go ahead`, `proceed`) are detected from the previous assistant message.

The gate also sets a **`mutating` flag** — `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | Wiki host via SSH | Remote `run_ssh` to `WIKI_HOST` |

**Incremental updates** are achieved via SHA-256 hash caching in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys. A `reset=True` flag forces a full rebuild.

**File filtering:** Only `.md`, `.yaml`, `.yml`, and `.py` files are collected. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. All text is passed through `redact_text()` before indexing.

The RAG node is resolved via `RAG_URL` from `config.py`, with hostname lookup against `inventory.json` for display labeling.

### Wiki Planner Integration

`_wiki_planner.py` defines which files and RAG queries feed each wiki page. For this page (`architecture/02-rag-and-triage.md`), it watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- RAG query: `capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings`

Changes to any watched file trigger a wiki regeneration cycle.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | `/chat/completions`, `/models` |
| `RAG_URL` | HTTP | `/index` — Qdrant upsert/delete |
| `WIKI_HOST` | SSH | Remote wiki repo file collection |

All three are defined in `config.py`. The router endpoint is queried with a 2.0–2.5 second timeout; the wiki SSH connection uses a 4-second connect timeout and 12-second overall timeout.

### Execution Flow

```
User Prompt
  → router_triage.classify_tier()     # CHAT | CODE | STRATEGY
  → capability_gate.evaluate_capability_gate()  # intent + tools
  → history_budget (context trimming)
  → runner.py dispatches to model or tool loop
```

The `sync_rag.py` tool runs independently, either on schedule or via explicit `rag_search` tool invocation. It calls `POST {RAG_URL}/index` to upsert vectors and delete stale entries.

### Telemetry

`telemetry_payload.py` tags each node with a `

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:14 PM EST.*
