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

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool-related keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, `service`, etc.) force CODE. Short prompts (≤ 4 words) with no known targets default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or times out (2.5 s), a final keyword check applies; the fallback default is CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It produces a strict JSON object:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "short phrase or null"
}
```

**Intent logic:**

- **REASONING** — Purely conceptual questions, math, or standalone coding help needing no live data.
- **ACTION_AVAILABLE** — Request to scan, audit, check, inspect, read, or list live state AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an external action no tool can perform.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate matching** uses `_top_candidates()`, a lightweight TF-style scorer that stems words from the prompt and context, then scores each tool in `REGISTRY` by name and description overlap. The top 8 candidates are passed to the LLM for final selection.

**Fast-path shortcuts** bypass the LLM for known patterns: incident keywords (`lesson`, `oom`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`; wiki curation keywords auto-match `curate_wiki`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python collector |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from the index. A `reset=True` flag forces a full rebuild.

**File filtering:** Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. All collected text passes through `redact_text()` to strip secrets before indexing.

### history_budget.py — Context Window Management

This module trims conversation history to fit within the model's token limit, ensuring the prompt + context never exceeds the configured budget. It is watched by `_wiki_planner.py` alongside the other core pipeline files.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Purpose |
|----------|---------|
| `ROUTER_URL` | OpenAI-compatible API for 3B triage/gate model |
| `RAG_URL` | Qdrant vector DB (`/index` endpoint for sync) |
| `WIKI_HOST` | Remote OtterWiki node (SSH for doc collection) |

All three are defined in `config.py` and imported by the respective modules.

### Wiki Planner Watch Paths

`_wiki_planner.py` monitors the following files for changes and triggers re-indexing or page regeneration:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`
- `tools/` directory (for tool registry changes)

### Model Resolution

`capability_gate.py` dynamically resolves the router model at runtime by calling `ROUTER_URL/models`. It parses the response for the first model ID, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable. The resolved model name is cached in `_ROUTER_MODEL` for the process lifetime.

### Telemetry

`telemetry_payload.py` tags nodes with a `role_badge` of `CONTROL PLANE` (master) or `WORKER`, aligning with the 3-tier asymmetric inference architecture where the control plane handles routing and the workers handle heavy reasoning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. VRAM isolation means keeping small models on GPU while larger models use separate resources. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt to ground the model's answers. |
| **TF** | Term Frequency — a simple text-scoring method counting word overlaps; used here for lightweight candidate matching. |
| **SHA-256**

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:22 AM EST.*
