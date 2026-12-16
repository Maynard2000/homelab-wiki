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

**Layer 2 — Keyword heuristics.** Two trigger lists are checked in order:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `node`, `gpu`, and others.

Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY. If the LLM call fails, a final keyword re-check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It produces a strict JSON classification:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No tools needed |
| `intent` | `ACTION_AVAILABLE` | Tool exists for task |
| `intent` | `ACTION_MISSING` | No tool can handle it |
| `mutating` | `bool` | Write/edit/deploy flagged |

**Candidate tool selection** (`_top_candidates`) uses a stem-matching algorithm against the `REGISTRY`. It extracts meaningful words (≥ 3 chars, stop-word filtered), stems them to 5 characters, and scores each registered tool by matching stems against tool names (weight 3) and descriptions (weight 2). The top 8 candidates are passed to the LLM for final intent classification.

**Special-case shortcuts** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected to handle multi-turn tool approval flows.

The router model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. Each document is SHA-256 hashed (first 16 hex chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries (deleted files) are removed. All text passes through `redact_text()` before indexing to strip secrets.

Wiki documents are collected by SSH-ing into `WIKI_HOST` and running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files.

### history_budget.py

Referenced in the pipeline and watched by `_wiki_planner.py`, this module manages context window sizing to ensure prompts stay within the target model's token limits. It is imported alongside `runner.py` and `web.py` as a core runtime dependency.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` tool monitors the following files for changes and triggers wiki regeneration:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

The wiki page `architecture/02-rag-and-triage.md` is generated from these source files with the RAG query: *"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"*.

### Key Endpoints & Config

| Config Key | Purpose |
|------------|---------|
| `ROUTER_URL` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | Qdrant vector DB endpoint |
| `WIKI_HOST` | Remote host for OtterWiki repo |

### Telemetry

The `telemetry_payload.py` module tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational context for monitoring.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. VRAM isolation means keeping small models on GPU while larger models are loaded only when needed. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt context so the LLM can give grounded, factual answers. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **Tier-0** | The first processing stage

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:22 AM EST.*
