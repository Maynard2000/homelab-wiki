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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc.) force CODE. Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words.

**Layer 4 — Hard fallback.** If the LLM call fails or times out (2.5 s), a final keyword check returns STRATEGY or defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It produces a strict JSON verdict:

- **`REASONING`** — Purely conceptual; no live data needed.
- **`ACTION_AVAILABLE`** — Requires live state AND a matching tool exists in `REGISTRY`.
- **`ACTION_MISSING`** — User requests an action no tool can perform.
- **`mutating`** — `true` only for explicit write/save/deploy/delete/commit requests.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: prompt words are stemmed to 5 characters, stop words are removed, and each tool's name + description is scored. Current-prompt matches score 2–3× higher than context-only matches. The top 8 candidates are passed to the 3B model for final intent classification.

**Hardcoded fast-paths** bypass the LLM for known patterns: incident-related keywords (`lesson`, `oom`, `incident`, `root cause`) auto-route to `rag_search`, `read_file`, and `grep_repo`. Wiki-curation cues trigger `curate_wiki`. Tool-creation confirmations (`yes`, `confirm`, `go ahead`) are detected from prior assistant context.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| OtterWiki | SSH to `WIKI_HOST`, `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is SHA-256 hashed (first 16 hex chars); unchanged files are skipped on incremental runs. A hash cache at `~/.cache/raphael_rag_hashes.json` tracks state. Deleted files are detected by comparing previous vs. current hash keys and removed from the index.

Wiki documents are fetched via SSH (`run_ssh`) with a 12-second timeout and 4-second connect timeout. All text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit the model's context window. `runner.py` is the final dispatcher — it receives the triage tier, capability verdict, and budgeted context, then routes to the appropriate model endpoint or tool execution loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compat API (3B model) |
| `RAG_URL` | Qdrant vector DB |
| `WIKI_HOST` | OtterWiki node (SSH) |

All three are defined in `config.py`. The router endpoint exposes `/models` (for model discovery) and `/chat/completions` (for inference). The RAG endpoint exposes `/index` for document upserts.

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **watch list** for automated wiki regeneration. Key watched files for this subsystem:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

When any watched file changes, the corresponding wiki page (`architecture/02-rag-and-triage.md`) is flagged for regeneration. The planner also tracks `tools/` directory changes for the tool registry page.

### Telemetry

`telemetry_payload.py` tags the control-plane node with `role_badge: "CONTROL PLANE"` (master) or `"WORKER"`, ensuring the routing infrastructure is distinguishable in monitoring dashboards.

### Execution Flow Summary

```
User Prompt
  → router_triage.classify_tier()     # CHAT / CODE / STRATEGY
  → capability_gate.evaluate()        # intent + tool match
  → history_budget.trim()             # fit context window
  → runner.dispatch()                 # model or tool loop
  → sync_rag (parallel)               # keep Qdrant index fresh
```

The entire Tier-0 pipeline runs on the 3B model, keeping VRAM free for larger models to handle actual reasoning tasks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU used to load model weights

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:13 AM EST.*
