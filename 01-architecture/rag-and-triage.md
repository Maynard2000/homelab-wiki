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
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others.

Short prompts (≤ 4 words) that contain no known hostnames or file extensions default to CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, the function falls back to a keyword-only heuristic defaulting to CODE.

### capability_gate.py — Intent & Tool Matching

`evaluate_capability_gate()` returns a structured dict with four fields:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | What the user wants |
| `matched_tools` | list of tool names | Tools that can fulfill the request |
| `mutating` | `true` / `false` | Whether the action writes/deploys |
| `missing_capability` | string or `null` | Gap description if no tool matches |

**Candidate matching** (`_top_candidates`) uses a lightweight TF-style scorer against the `REGISTRY` tool table. It extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and from prior context (weight 1), then returns the top 8 candidates.

**Special-case fast paths** bypass the LLM gate entirely:

- Incident keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) auto-route to `rag_search`, `read_file`, `grep_repo`.
- Wiki-related keywords route to `curate_wiki`.
- Tool-creation confirmation phrases (`yes`, `confirm`, `go ahead`, `stage it`) are detected from `prev_assistant` context.

The model name is resolved dynamically from `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

`sync_rag.py` rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` repo | `~/homelab-iac` (local) |
| `lab-runner` repo | `~/lab-runner` (local) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. `inventory.json` and `static/sw.js` are explicitly excluded.

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Stale entries (files deleted since last sync) are detected and removed from Qdrant. A `reset=True` flag forces a full rebuild.

All document text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatch point — it selects the model endpoint based on the tier from `router_triage.py` and the intent from `capability_gate.py`, then executes the prompt or tool call.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module declares a **file watch list** for the architecture page:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files trigger a wiki regeneration for the `architecture/02-rag-and-triage.md` slug. The planner also pulls in `inventory.json`, `profile_infra.yaml`, and `config.py` as context files for the 3-tier architecture documentation.

### Configuration Dependencies

| Config Key | Used By | Purpose |
|------------|---------|---------|
| `ROUTER_URL` | `router_triage.py`, `capability_gate.py` | OpenAI-compatible endpoint |
| `RAG_URL` | `sync_rag.py` | Qdrant server address |
| `WIKI_HOST` | `sync_rag.py` | SSH target for OtterWiki docs |
| `REGISTRY` | `capability_gate.py` | Tool name/description table |

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags the node role as `CONTROL PLANE` or `WORKER` based on whether the host is the master node, ensuring routing decisions are logged with cluster topology context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Tier-0** | The first processing layer — lightweight routing/triage before any heavy model runs |
| **VRAM** | Video Random-Access Memory — GPU memory; "VRAM isolation" means keeping

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:50 AM EST.*
