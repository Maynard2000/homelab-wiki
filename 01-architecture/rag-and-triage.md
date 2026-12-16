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

**Layer 2 — Keyword triggers.** A curated list of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or times out (2.5 s), a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines **what kind of action** is needed:

- **REASONING** — Purely conceptual; no live cluster data, file scan, or wiki lookup needed.
- **ACTION_AVAILABLE** — The request requires live data *and* a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — The user commands an action no registered tool can perform.

The gate also sets a **`mutating`** flag (`true` only for write, save, edit, restart, deploy, create, delete, or commit intents) to gate destructive operations behind confirmation.

**Candidate matching** uses `_top_candidates()`, a lightweight TF-style scorer that stems words from the prompt and context, then scores every tool in `REGISTRY` by name/description overlap. The top 8 candidates are passed to the LLM alongside a structured `GATE_PROMPT` that demands strict JSON output.

**Hard-coded shortcuts** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `root cause`) auto-match `rag_search`, `read_file`, and `grep_repo`. Tool-creation flows (`create_tool`) and confirmation cues (`yes`, `confirm`, `go ahead`) are also handled deterministically.

### sync_rag.py — Vector Index Builder

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| OtterWiki | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. A **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`) enables incremental updates — only changed or new files are re-indexed. Deleted files are detected and removed from the index. All text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher that selects the model endpoint based on the tier and intent, executes tool loops, and returns results.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Endpoint | Role |
|---------|----------|------|
| `ROUTER_URL` | `/chat/completions`, `/models` | 3B triage + gate LLM |
| `RAG_URL` | `/index` | Qdrant vector store |
| `WIKI_HOST` | SSH (port 22) | OtterWiki repo access |

All URLs are defined in `config.py`. The router model is discovered dynamically via `/models`; if the call fails, it falls back to `qwen2.5-3b-instruct`.

### Wiki Planner Integration

The `_wiki_planner.py` module watches these files for changes and triggers RAG re-indexing:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`
- `tools/` directory (for registry changes)

This ensures the vector index stays current with code changes without manual intervention.

### Telemetry

`telemetry_payload.py` tags each node with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational visibility into which tier-0 components run where.

### Execution Flow Summary

```
User Prompt
  → router_triage.classify_tier()     # CHAT / CODE / STRATEGY
  → capability_gate.evaluate()        # REASONING / ACTION_AVAILABLE / ACTION_MISSING
  → history_budget.trim()             # fit context window
  → runner.dispatch()                 # model call or tool loop
  → (optional) rag_search             # Qdrant vector lookup
```

The entire Tier-0 pipeline runs on the 3B model, keeping VRAM free for larger reasoning models. The RAG pipeline runs independently, syncing on file changes or on demand via the `sync_rag` tool.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt so the LLM answers from real data, not just training. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:41 PM EST.*
