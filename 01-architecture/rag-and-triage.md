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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, `service`, etc.) force CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or times out (2.5 s), a final keyword check applies; the fallback default is CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It produces a structured JSON verdict:

- **`REASONING`** — Purely conceptual; no tools needed.
- **`ACTION_AVAILABLE`** — A registered tool can fulfill the request.
- **`ACTION_MISSING`** — No tool exists for the requested action.
- **`mutating`** — `true` only when the user explicitly asks to write, deploy, restart, delete, or commit.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring function: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 tools from `REGISTRY`.

**Fast-path overrides** bypass the LLM for known patterns — e.g., incident-related keywords (`lesson`, `oom`, `root cause`) auto-match `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected to handle multi-turn tool staging flows.

The gate model is resolved dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Incremental updates use SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json` — only changed or new files are re-indexed. Deleted files are detected and removed from the index. All text passes through `redact_text()` before indexing to strip secrets.

The index endpoint is `RAG_URL/index`. The `_rag_node_label()` helper resolves the RAG host's IP to a human-readable `hostname (IP)` pair using `inventory.json`.

### history_budget.py — Context Window Management

Referenced in the wiki planner watch list alongside the core pipeline files, `history_budget.py` ensures conversation history stays within the model's token limit before dispatch.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a watch configuration for the architecture page `architecture/02-rag-and-triage.md`. It monitors these files for changes:

- `capability_gate.py`
- `router_triage.py`
- `history_budget.py`
- `web.py`
- `runner.py`
- `sync_rag.py`

When any watched file changes, the wiki planner triggers regeneration of the corresponding documentation page, pulling in relevant source files and RAG context.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible LLM endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki repo |

### Tool Registry Integration

`capability_gate.py` imports `REGISTRY` from `tools/__init__.py`. Each tool entry provides a `desc` field used for candidate matching. The `rag_search` tool is conditionally checked (`if "rag_search" in REGISTRY`) before fast-path activation, ensuring graceful degradation if the tool is unavailable.

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` of `CONTROL PLANE` (master) or `WORKER`, aligning with the 3-tier architecture where the control plane handles Tier-0 routing decisions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. VRAM isolation means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt for grounded answers. |
| **TF** | Term Frequency — a simple text-scoring method counting keyword occurrences. |
| **LLM** | Large Language Model — a neural network that

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:01 PM EST.*
