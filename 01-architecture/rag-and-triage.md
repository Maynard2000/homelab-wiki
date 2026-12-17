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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) escalate to STRATEGY. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) route to CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns a single word. If the call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

- **`REASONING`** — Purely conceptual; no live cluster data needed.
- **`ACTION_AVAILABLE`** — A tool in the registry can fulfill the request.
- **`ACTION_MISSING`** — No tool can perform the requested action.
- **`mutating`** — `true` only if the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: prompt words are stemmed to 5 characters, stop words are removed, and each registry tool's name + description is scored. The top 8 candidates are passed to the LLM gate prompt for final classification.

**Fast-path overrides** exist for common patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) immediately match `rag_search`, `read_file`, and `grep_repo`. Wiki curation keywords trigger `curate_wiki`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected when the previous assistant message offered a tool creation or mutation.

The router model name is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

`sync_rag.py` builds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` repo | `~/homelab-iac` (local) |
| `lab-runner` repo | `~/lab-runner` (local) |
| OtterWiki pages | SSH to `WIKI_HOST`, `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. `inventory.json` and `static/sw.js` are explicitly excluded.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Stale entries (files deleted since last sync) are detected and removed from Qdrant. A `reset=True` flag forces a full rebuild.

All document text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the tier classification and gate verdict, selects the target model, and executes the prompt or tool call.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **file-watch map** that triggers wiki regeneration when core pipeline files change. The watched set for this subsystem includes:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

When any of these files change, the planner regenerates the `architecture/02-rag-and-triage.md` wiki page, pulling in the relevant source files and querying RAG with: *"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"*.

### Key Endpoints & Config

| Config Key | Usage |
|------------|-------|
| `ROUTER_URL` | OpenAI-compatible endpoint for triage + gate |
| `RAG_URL` | Qdrant server for vector search |
| `WIKI_HOST` | SSH target for OtterWiki doc extraction |

The RAG node label is resolved by matching `RAG_URL`'s hostname against `inventory.json` entries, producing a human-readable `hostname (IP)` label for telemetry.

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — ensuring the routing layer is always identifiable in monitoring output.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The first processing layer; lightweight routing/triage before any heavy model runs |
| **VRAM** | Video RAM — GPU memory; the scarce resource that 3B-model isolation protects |
| **3B / 14B / 32B** | Model parameter counts (3 billion, 14 billion, 32 billion); smaller = faster, less memory |
| **CHAT / CODE / STRATEGY** | Three complexity tiers: casual chat, single-file ops, multi-file architecture work |
|

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:07 AM EST.*
