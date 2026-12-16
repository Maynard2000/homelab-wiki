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

**Layer 2 — Keyword heuristics.** Three trigger sets are checked in order:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`.
- **Chat filter:** Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT.
- **Tool triggers:** `hardware`, `ram`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, etc. map to CODE.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier word. If the LLM call fails, a final keyword re-check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines **what the prompt actually needs**:

- **`_get_router_model()`** queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct`.
- **`_top_candidates(prompt, context, k=8)`** performs a lightweight TF-style match against the `REGISTRY` tool dictionary. It stems words to 5 characters, scores tool name matches at 3× and description matches at 2×, and returns the top-k candidates with truncated descriptions.
- **`evaluate_capability_gate()`** applies rule-based overrides before LLM classification:
  - **Tool-creation flow:** Detects `create_tool` / `make a tool` cues and confirmation phrases (`yes`, `confirm`, `go ahead`) from prior assistant context.
  - **RAG escalation:** Prompts containing `lesson`, `oom`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`.
  - **Wiki curation:** Detects `curate_wiki` intent when that tool is registered.
  - **LLM classification:** Remaining prompts are sent to the router model with a strict JSON schema requesting `intent` (REASONING / ACTION_AVAILABLE / ACTION_MISSING), `matched_tools`, `mutating` flag, and `missing_capability`.

The `mutating` flag is set `true` only when the user explicitly requests write, save, edit, restart, deploy, create, delete, or commit operations — this gates destructive actions behind confirmation.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector store from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local `rglob` scan |
| lab-runner | `~/lab-runner` | Local `rglob` scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python JSON dump |

**Incremental indexing** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or new/deleted files) are re-indexed. A `reset=True` flag forces a full rebuild.

**Filtering rules:**
- Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`.
- Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- Sensitive files excluded: `inventory.json`, `static/sw.js`.
- All text passes through `redact_text()` before indexing.

Wiki documents are collected via SSH to `WIKI_HOST`, running an inline Python script that walks `/opt/otterwiki/app-data/repository` and outputs JSON. The `_rag_node_label()` helper resolves the RAG host's IP to a human-readable `hostname (IP)` label using `inventory.json`.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list alongside the core pipeline files, `history_budget.py` manages conversation history to stay within model token limits. It is imported and invoked by `runner.py` during prompt assembly.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines a **file-watch manifest** for the architecture page:

```
watch: [capability_gate.py, router_triage.py,
        history_budget.py, web.py, runner.py, sync_rag.py]
```

When any watched file changes, the wiki planner flags the page for regeneration, ensuring documentation stays in sync with code.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant index endpoint |
| `WIKI_HOST` | `sync_rag.py` | Remote OtterWiki SSH target |

### Tool Registry Integration

`capability_gate.py` imports `REGISTRY` from `tools/__init__.py`. Each tool entry provides a `desc` field used for candidate matching. The `rag_search` and `curate_wiki` tools are checked for existence before rule-based overrides fire, making the gate resilient to partial tool deployments.

### Telemetry

The `telemetry_payload.py` module tags the master node with `role_badge: "CONTROL PLANE"` and worker nodes with `"WORKER"`, providing operational visibility into which node is handling Tier-0 routing.

## Learning Corner:

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:07 PM EST.*
