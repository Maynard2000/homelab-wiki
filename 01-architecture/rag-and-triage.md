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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override all other logic:

- `@router` / `@3b` → **CHAT**
- `@14b` / `@tactician` → **CODE**
- `@32b` / `@35b` / `@strategist` / `@think` → **STRATEGY**

**Layer 2 — Length heuristic.** Prompts ≥ 601 characters are automatically escalated to **STRATEGY**.

**Layer 3 — Keyword triggers.** Two trigger lists are checked:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others.

Short prompts (≤ 4 words) that contain no known target hostnames or file extensions default to **CHAT**.

**Layer 4 — LLM fallback.** If no heuristic matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, a final keyword check defaults to **STRATEGY** or **CODE**.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It uses a **candidate-matching** approach:

1. **`_top_candidates(prompt, context, k=8)`** performs stem-based keyword matching against the `REGISTRY` (tool registry). Current-prompt stems score 3× (name match) or 2× (description match); context stems score 1×. The top 8 candidates are passed to the LLM.

2. **`GATE_PROMPT`** instructs the 3B model to return strict JSON with four fields:

| Field | Values | Meaning |
|-------|--------|---------|
| `intent` | `REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING` | What the prompt needs |
| `matched_tools` | list of tool names | Which tools apply |
| `mutating` | `true`/`false` | Will it write/change state? |
| `missing_capability` | string or `null` | What's unavailable |

3. **Hard-coded overrides** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` are forced to `ACTION_AVAILABLE` with `rag_search`, `read_file`, and `grep_repo` tools. Confirmation cues (`yes`, `confirm`, `go ahead`) and tool-creation cues (`create a tool`, `scaffold a tool`) are also handled deterministically.

The router model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates a **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `WIKI_HOST` remote | SSH + Python script |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is SHA-256 hashed (first 16 hex chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed; stale entries are deleted. All text passes through `redact_text()` before indexing to strip secrets.

The wiki collection runs over SSH on `WIKI_HOST`, executing a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files.

### history_budget.py & runner.py

`history_budget.py` manages conversation context to stay within model token limits. `runner.py` is the final dispatch point — it receives the triage tier, capability gate result, and budgeted context, then routes to the appropriate model endpoint or executes matched tools.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module defines file-watch groups that trigger wiki regeneration. The Tier-0 architecture page watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

The tool registry page watches the entire `tools/` directory.

### Key Endpoints & Config

| Config Key | Purpose |
|------------|---------|
| `ROUTER_URL` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | Qdrant instance for vector search |
| `WIKI_HOST` | Remote host running OtterWiki |

### Telemetry

The telemetry payload (`telemetry_payload.py`) tags nodes with a `role_badge` — `CONTROL PLANE` for the master node, `WORKER` for others — providing operational visibility into the 3-tier asymmetric inference architecture.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector database and injecting them into the prompt so the LLM answers from real data, not just training memory. |
| **Qdrant** |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:59 AM EST.*
