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

**Layer 1 — Explicit directives.** User-supplied `@` tags override all logic: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) route to CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** On timeout or error, the script falls back to keyword matching; if still ambiguous, it defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage, `capability_gate.py` evaluates whether the prompt requires live cluster data or tool execution. It produces a JSON verdict:

- **`REASONING`** — Purely conceptual; no tools needed.
- **`ACTION_AVAILABLE`** — A registered tool can fulfill the request.
- **`ACTION_MISSING`** — No tool exists for the requested action.

The gate also sets a **`mutating`** flag (true only for explicit write/edit/deploy/delete/commit requests) and populates `matched_tools` from the `REGISTRY`.

**Candidate selection** uses `_top_candidates()`, which scores every tool in `REGISTRY` against the prompt and prior context using stem-matching (5-character prefixes). Current-prompt stems score 3× in tool names and 2× in descriptions; context-only stems score 1×. The top 8 candidates are passed to the LLM for final classification.

**Hard-coded shortcuts** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, and `grep_repo`. Tool-creation confirmation flows (`"yes"`, `"confirm"`, `"stage it"`) are detected from `prev_assistant` context.

The gate discovers the router model dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

`sync_rag.py` rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is SHA-256 hashed (first 16 hex chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries are deleted. All text passes through `redact_text()` before indexing to strip secrets.

The index endpoint is `RAG_URL/index`. Wiki documents are collected via SSH to `WIKI_HOST`, reading from `/opt/otterwiki/app-data/repository`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible LLM (3B triage/gate) |
| `RAG_URL` | Qdrant vector DB (`/index`) |
| `WIKI_HOST` | OtterWiki server (SSH) |

All three are defined in `config.py` and consumed by the respective modules.

### Wiki Planner Integration

`_wiki_planner.py` defines page slugs that map to source files and RAG queries. The `architecture/02-rag-and-triage` slug watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py` — any change triggers a wiki regeneration for this page.

### Telemetry

`telemetry_payload.py` tags nodes with a `role_badge` of `CONTROL PLANE` (master) or `WORKER`, aligning with the 3-tier asymmetric inference architecture where the control plane runs lightweight routing models.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where a model retrieves relevant documents from a vector store before generating an answer, grounding responses in real data. |
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory so large models aren't competing for space. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here to detect file changes by comparing short hex prefixes. |
| **Tier-0** | The first processing layer — lightweight routing/triage that runs before any heavy model is invoked. |
| **OpenAI-compatible** | An API that mimics OpenAI's `/chat/completions` and `/models` endpoints, allowing any local model server to be used as a drop-in replacement. |
| **REGISTRY** | The Python dictionary in `tools

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:33 PM EST.*
