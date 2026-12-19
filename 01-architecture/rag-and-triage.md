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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all heuristics:

| Mention | Tier |
|---------|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

**Layer 2 — Keyword triggers.** Hard-coded trigger lists fire before any model call:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **[CHAT](/glossary#chat) heuristic:** Prompts ≤ 4 words with no known target host or file extension default to CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, `list`, and others.

**Layer 3 — Model fallback.** If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** On model timeout or failure, a final keyword check defaults to STRATEGY or [CODE](/glossary#code).

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines **what the system should do**:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Conceptual question; no live data needed |
| `ACTION_AVAILABLE` | Needs live data; matching tool exists |
| `ACTION_MISSING` | Needs external action; no tool available |

The gate also sets a `mutating` boolean — `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring function: it extracts stemmed words from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 tools from `REGISTRY`.

**Hard-coded fast paths** bypass the model entirely for known patterns — e.g., prompts containing `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`.

The gate calls `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| OtterWiki | SSH to `WIKI_HOST`, `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed; stale entries (deleted files) are removed. Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`. Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.

All collected text passes through `redact_text()` before indexing to strip secrets. The index endpoint is `{RAG_URL}/index`.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit the model's context window. `runner.py` is the final dispatcher — it receives the tier, intent, matched tools, and budgeted context, then routes to the appropriate model or executes tool calls in a loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible API (3B model) |
| `RAG_URL` | Qdrant vector DB (`/index` for sync) |
| `WIKI_HOST` | OtterWiki SSH target |

All three are defined in `config.py` and consumed by the pipeline scripts.

### Wiki Planner Integration

`_wiki_planner.py` defines a page spec for this subsystem (`architecture/02-rag-and-triage.md`) with:

- **Watched files:** `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`.
- **RAG query:** `capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings`.
- **Source files:** The six Python modules above plus `inventory.json`, `profile_infra.yaml`, `config.py`.

This ensures the wiki page auto-regenerates when any pipeline component changes.

### Telemetry

`telemetry_payload.py` tags the node with `role_badge: "CONTROL PLANE"` when running as master, `"WORKER"` otherwise — relevant for distributed deployments where the capability gate runs on the control-plane node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory; "VRAM isolation" means keeping small models on separate GPU memory from large ones |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store before generating an answer |
| **TF** | Term Frequency — a simple text-scoring method counting keyword occurrences |
| **SHA-256** | Secure Hash Algorithm 256-bit — used here for file-change detection via content hashing |
| **Qdr

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:59 AM EST.*
