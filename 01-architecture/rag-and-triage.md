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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword triggers.** A set of `strat_triggers` (e.g., "architect", "refactor", "ansible", "playbook", "systemd") forces STRATEGY. A set of `tool_triggers` (e.g., "status", "scan", "deploy", "wiki", "gpu") forces CODE. Short prompts (≤ 4 words) with no known host or file targets default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct` at `temperature=0.0` and `max_tokens=6`. The response is parsed for one of the three tier words. If the call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It uses a **structured JSON prompt** (`GATE_PROMPT`) that instructs the 3B model to return:

- **`intent`**: `REASONING` (no tools needed), `ACTION_AVAILABLE` (tools match), or `ACTION_MISSING` (no tool can fulfill the request).
- **`matched_tools`**: list of tool names from the registry.
- **`mutating`**: `true` only if the user explicitly asks to write, deploy, restart, delete, or commit.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring approach: it extracts stemmed words from the prompt and prior context, scores each tool in `REGISTRY` by name/description overlap, and returns the top 8 candidates. This avoids embedding calls for tool matching.

**Hard-coded fast paths** bypass the LLM for common patterns — e.g., prompts mentioning "lesson", "OOM", or "root cause" immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues ("yes", "confirm", "go ahead") are detected to handle multi-turn tool approval flows.

The router model name is resolved dynamically via `GET /models` and cached in `_ROUTER_MODEL`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is redacted via `redact_text()` before indexing.

**Incremental updates** are achieved through a SHA-256 hash cache stored at `~/.cache/raphael_rag_hashes.json`. On each run, only files whose content hash has changed are re-indexed. Deleted files (present in the cache but missing from the current scan) are removed from the index. A `reset=True` flag forces a full rebuild.

The RAG endpoint is configured via `RAG_URL` in `config.py`, with the index endpoint at `{RAG_URL}/index`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Endpoint | Protocol |
|---------|----------|----------|
| Router (3B) | `ROUTER_URL` (`/chat/completions`, `/models`) | HTTP (OpenAI-compat) |
| Qdrant | `RAG_URL` (`/index`) | HTTP |
| OtterWiki | `WIKI_HOST` (SSH) | SSH |

All URLs are defined in `config.py` and consumed by the respective modules.

### Wiki Planner Integration

The `_wiki_planner.py` module watches the core pipeline files (`capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`) and triggers wiki page regeneration when any of them change. The architecture page (`architecture/02-rag-and-triage.md`) is specifically keyed to RAG queries about the capability gate, triage, and sync pipeline.

### File Watch List

The planner monitors these files for changes that warrant a wiki refresh:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`
- `tools/` directory (for tool registry changes)

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` of `CONTROL PLANE` (master) or `WORKER`, aligning with the 3-tier asymmetric inference architecture where the control plane handles routing and triage.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. VRAM isolation means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt context. |
| **TF** | Term Frequency — a simple text-scoring method counting word occurrences; used here for lightweight tool matching. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used to detect file changes. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for RAG. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:48 PM EST.*
