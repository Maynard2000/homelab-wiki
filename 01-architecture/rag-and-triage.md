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
- **CHAT filter:** Short prompts (≤ 4 words) with no known host or file-extension targets are classified CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, `list`, and others.

**Layer 3 — Model fallback.** If no heuristic fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword. On timeout or failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires **live cluster actions** or is purely conceptual. It returns a structured JSON verdict:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING` | No tools needed |
| `intent` | `ACTION_AVAILABLE` | Tool match found |
| `intent` | `ACTION_MISSING` | No tool can help |
| `mutating` | `bool` | Write/deploy/delete flagged |

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scorer: it extracts stemmed words from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 tools from `REGISTRY`.

**Special-case routing** includes:
- Incident keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) auto-route to `rag_search`, `read_file`, `grep_repo`.
- Wiki curation keywords trigger `curate_wiki` if registered.
- Tool creation flows (`create_tool`) are detected via cue phrases and confirmation patterns from previous assistant turns.

The gate model is resolved dynamically from `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local file scan |
| `lab-runner` | `~/lab-runner` | Local file scan |
| `otterwiki` | Remote via SSH | `run_ssh` to `WIKI_HOST` |

**Incremental indexing** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from the index.

**File filtering:**
- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`.
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- **Explicitly excluded:** `inventory.json`, `static/sw.js`.

All collected text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the target model's context window. `runner.py` is the final dispatcher — it receives the triage tier, capability verdict, and budgeted context, then routes to the appropriate model endpoint or executes matched tools in a loop.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines file-watch groups that trigger wiki regeneration. The architecture page watches:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

Changes to any of these files flag the `architecture/02-rag-and-triage.md` wiki page for re-sync.

### Key Configuration Values

| Config Key | Role |
|------------|------|
| `ROUTER_URL` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | Qdrant server base URL |
| `WIKI_HOST` | SSH target for OtterWiki repo |

### Telemetry

The telemetry payload tags nodes with `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational context in logs and dashboards.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The first processing layer; lightweight routing/triage before heavy inference |
| **VRAM** | Video Random-Access Memory — GPU memory; isolation means keeping small models on separate GPU resources |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM answers |
| **Qdrant** | An open-source vector database used to store and search document embeddings |
| **TF-style scorer** | Term-frequency scoring; ranks tools by keyword overlap with the prompt |
| **SHA-256** | A cryptographic hash function used to detect file changes for incremental indexing |
| **OpenAI-compatible** | An API endpoint that mimics OpenAI's `/

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:22 AM EST.*
