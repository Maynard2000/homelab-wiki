# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the **Tier-0 intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **VRAM isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

The pipeline flows through four sequential components:

1. **`router_triage.py`** — Classifies prompts into three tiers: **CHAT**, **CODE**, or **STRATEGY**.
2. **`capability_gate.py`** — Determines intent, matches candidate tools, and flags mutating operations.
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

This script classifies prompts using a **three-layer decision cascade**:

**Layer 1 — Explicit directives.** User-supplied `@` tags override all heuristics:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword heuristics.** Two trigger lists fire before any model call:

- **STRATEGY triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **CHAT filter:** Prompts ≤ 4 words with no known host/file targets are classified CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, `list`, and others.

**Layer 3 — Model fallback.** If no heuristic fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier word. On timeout or failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates the prompt against the **tool registry** (`REGISTRY` from `tools/__init__.py`). It produces a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No live data needed |
| | `ACTION_AVAILABLE` | Tool match found |
| | `ACTION_MISSING` | No tool can help |
| `matched_tools` | list | Candidate tool names |
| `mutating` | bool | Write/deploy/delete intent |
| `missing_capability` | str/null | Gap description |

**Candidate selection** (`_top_candidates`) uses a lightweight stem-matching algorithm: it extracts words ≥ 3 chars from the prompt (minus stop words), stems them to 5 characters, and scores each tool's name + description. Current-prompt stems score 2–3× higher than context-only stems. The top 8 candidates are passed to the 3B model for final classification.

**Fast-path overrides** bypass the model entirely for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `proceed`) are detected when the previous assistant message offered a `create_tool` or mutating action.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is **redacted** via `redact_text()` before indexing. Incremental updates use a SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) — only changed or new files are re-indexed. Deleted files are detected by comparing previous vs. current hash keys. The index endpoint is `RAG_URL/index`.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list and file dependencies, `history_budget.py` manages conversation history to stay within model token limits. It is imported alongside `runner.py` and `web.py` as a core pipeline module.

## 3. Deployment & Wiring

### File Dependencies

The wiki planner (`_wiki_planner.py`) declares the following file set for the architecture page:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, tools/sync_rag.py
```

All files live under `RUNNER_DIR` (i.e., `~/lab-runner/`). The planner watches these files for changes and triggers wiki regeneration.

### Configuration

| Config Key | Source | Purpose |
|------------|--------|---------|
| `ROUTER_URL` | `config.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `config.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `config.py` | Remote host for OtterWiki repo |

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` otherwise — providing operational context for the routing layer.

### Wiki Planner Integration

The `_wiki_planner.py` module maps this subsystem to the slug `architecture/02-rag-and-triage.md` with the RAG query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`. It pulls source files, extra context, and watch lists to keep the wiki page synchronized with code changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The first processing layer; lightweight routing/triage before heavy inference |
| **VRAM** | Video RAM — GPU memory; isolation means keeping small models on separate GPU memory from large ones |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers |
| **Qdrant** | An open-source vector database

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:27 AM EST.*
