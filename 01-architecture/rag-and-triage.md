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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** A tuple of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. A second tuple of tool-related keywords (`hardware`, `ram`, `status`, `health`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) forces CODE.

**Layer 3 — LLM fallback.** If no keyword matches, the prompt (truncated to 500 chars) is sent to `ROUTER_URL/chat/completions` with `qwen2.5-3b-instruct`, `max_tokens=6`, `temperature=0.0`. The response is parsed for one of the three tier words.

**Layer 4 — Default.** If the LLM call fails, a final keyword check returns STRATEGY or falls back to CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires **live cluster actions** or is purely conceptual. It produces a JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` / `ACTION_AVAILABLE` / `ACTION_MISSING` | Does the task need tools? |
| `matched_tools` | list of tool names | Which registry tools apply |
| `mutating` | `bool` | Will state be changed? |
| `missing_capability` | string or `null` | What's unavailable? |

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scorer: it extracts stemmed words from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 tools from `REGISTRY`.

**Fast-path overrides** bypass the LLM for known patterns — e.g., prompts containing `lesson`, `oom`, `incident`, or `root cause` immediately trigger `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`yes`, `confirm`, `go ahead`) are detected to handle multi-turn tool staging.

The gate model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local `rglob` scan |
| `lab-runner` | `~/lab-runner` | Local `rglob` scan |
| OtterWiki | `WIKI_HOST` remote | SSH + `rglob` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is **redacted** via `redact_text()` before indexing.

Incremental updates use a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`). Only files whose digest changed are re-indexed; stale entries (deleted files) are removed. A `reset=True` flag forces a full rebuild.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible LLM (3B model) |
| `RAG_URL` | Qdrant vector DB (`/index` endpoint) |
| `WIKI_HOST` | OtterWiki server (SSH access) |

All three are defined in `config.py` and consumed by the pipeline scripts.

### File Watch & Wiki Planner

The `_wiki_planner.py` module defines a **watch list** for automatic wiki regeneration. The `architecture/02-rag-and-triage` page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

When any watched file changes, the wiki planner triggers a rebuild of the corresponding documentation page using the RAG query `"capability_gate router_triage history_budget tool loop sync_rag Qdrant embeddings"`.

### Execution Flow

```
User Prompt
  → router_triage.classify_tier()     # CHAT | CODE | STRATEGY
  → capability_gate.evaluate()        # intent + tools + mutating
  → history_budget (trim context)     # stay within token limits
  → runner.py dispatch                # model or tool execution
  → sync_rag (background)             # keep Qdrant index fresh
```

The `sync_rag` tool is registered in the tool registry and can be invoked directly by the user or triggered automatically. It uses `run_ssh()` for remote wiki collection and posts documents to `RAG_URL/index`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU; the reason a small 3B model is used for routing to avoid loading large models into GPU memory unnecessarily. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector database and injected into the prompt so the LLM can give grounded, factual answers. |
| **TF-style scorer** | Term-Frequency style scoring — a simple relevance algorithm that counts how often keywords from the prompt appear in tool names/descriptions to rank candidates. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to fingerprint file contents so only changed files are re-index

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:35 AM EST.*
