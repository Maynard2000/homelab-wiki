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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all heuristics: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword triggers.** A set of `strat_triggers` (e.g., `architect`, `refactor`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT. A broader `tool_triggers` list (`hardware`, `status`, `scan`, `deploy`, `git`, `wiki`, `rag`, etc.) routes to CODE.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

- **`REASONING`** — Purely conceptual; no live cluster data or tool needed.
- **`ACTION_AVAILABLE`** — A tool in the registry can fulfill the request.
- **`ACTION_MISSING`** — No tool can perform the requested action.
- **`mutating`** — `true` only when the user explicitly asks to write, deploy, restart, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed words (first 5 chars for words ≥ 6) from the prompt and prior context, scores each registry tool's name and description, and returns the top 8 matches. Hard-coded shortcuts exist for specific patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`.

The gate also detects **create-tool workflows**: if the previous assistant message offered to create a tool via `create_tool`, and the user confirms (`yes`, `confirm`, `go ahead`), the gate routes accordingly.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | Wiki host via SSH | Remote `run_ssh` to `WIKI_HOST` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. A **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`) enables incremental updates — only changed or new files are re-indexed. Deleted files are detected by comparing current keys against previous hashes. All text passes through `redact_text()` before indexing to strip secrets.

The `RAG_URL` config value points to the Qdrant instance; `_rag_node_label()` resolves it to a human-readable hostname via `inventory.json`.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the tier classification and capability gate verdict, selects the appropriate model endpoint, and executes the prompt or tool call.

## 3. Deployment & Wiring

### Watched Files & Wiki Sync

The `_wiki_planner.py` module defines which files trigger wiki regeneration. The RAG/triage page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files flag the wiki page for re-sync via the planner's `watch` list.

### Ports & Endpoints

| Endpoint | Protocol | Role |
|----------|----------|------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | 3B model inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search & indexing |
| `WIKI_HOST` | SSH | OtterWiki repo access |

All three are defined in `config.py`. The router endpoint must expose `/models` and `/chat/completions`. The Qdrant instance must accept document upserts at the `/index` path.

### Telemetry

`telemetry_payload.py` tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — providing operational context for monitoring dashboards.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. VRAM isolation means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt for grounded answers. |
| **TF** | Term Frequency — a simple scoring method counting how often query terms appear in a document or description. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash used here to detect file changes efficiently. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **Tier-0** | The first processing layer — lightweight routing/triage before any heavy model inference. |
| **CHAT / CODE / STRATEGY** | Three complexity tiers: casual conversation, single-file/script tasks, and multi-file

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:54 AM EST.*
