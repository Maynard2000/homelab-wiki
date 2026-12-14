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
- **CHAT filter:** Prompts ≤ 4 words with no known host or file-extension targets are classified CHAT.
- **CODE triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `gpu`, `list`, and others.

**Layer 3 — Model fallback.** If no heuristic matches, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. If the model call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true | false,
  "missing_capability": "description or null"
}
```

**Intent classification rules:**

- **REASONING** — Purely conceptual, math, or standalone coding help needing no live cluster data.
- **ACTION_AVAILABLE** — Request to scan, audit, check, inspect, read, or list live state AND a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no tool can perform. Conversational statements are never classified as ACTION_MISSING.

**Mutating flag** is set `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate matching** uses `_top_candidates()`, which scores every tool in `REGISTRY` by stem-matching against the prompt and prior context. Tool names score 3×, descriptions 2×. The top 8 candidates are passed to the 3B model for final intent classification.

**Special-case shortcuts** bypass the model for known patterns:

- Incident keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) auto-match `rag_search`, `read_file`, `grep_repo`.
- Wiki curation keywords auto-match `curate_wiki`.
- Tool creation flows detect `create_tool` confirmation cues from prior assistant messages.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local repo) |
| `lab-runner` | `~/lab-runner` (local repo) |
| `otterwiki` | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose content hash changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from the index.

**File filtering:**

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`.
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- **Explicitly excluded files:** `inventory.json`, `static/sw.js`.

All collected text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py & runner.py

`history_budget.py` manages the conversation context window, trimming older messages to stay within the model's token limit. `runner.py` is the final dispatcher — it receives the tier classification and gate verdict, selects the appropriate model endpoint, and executes the prompt or tool call.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines file-watch groups that trigger wiki regeneration. The architecture page watches:

```
capability_gate.py, router_triage.py, history_budget.py,
web.py, runner.py, sync_rag.py
```

Changes to any of these files flag the `architecture/02-rag-and-triage` wiki page for rebuild.

### Key Endpoints & Configuration

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `config.py` | Qdrant server base URL |
| `WIKI_HOST` | `config.py` | SSH target for OtterWiki repo |

The router model is discovered dynamically via `GET {ROUTER_URL}/models`, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

### Telemetry

The `telemetry_payload.py` module tags each node with a `role_badge` — **CONTROL PLANE** for the master node, **WORKER** for others — providing operational visibility into which tier of the 3-tier architecture is handling requests.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The lightweight routing/triage layer that runs before any heavy model, using a small 3

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:43 AM EST.*
