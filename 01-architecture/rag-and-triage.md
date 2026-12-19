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

**Layer 2 — Keyword triggers.** A tuple of strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Tool-related keywords (`hardware`, `ram`, `status`, `scan`, `check`, `deploy`, `git`, `gpu`, `wiki`, `rag`, etc.) force CODE.

**Layer 3 — LLM fallback.** If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words.

**Layer 4 — Default.** If the LLM call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster data or tool execution. It uses a **structured JSON prompt** (`GATE_PROMPT`) that instructs the 3B model to return:

```json
{"intent": "REASONING|ACTION_AVAILABLE|ACTION_MISSING",
 "matched_tools": ["name"], "mutating": bool,
 "missing_capability": "phrase or null"}
```

**Intent definitions:**

- **REASONING** — Purely conceptual; no live data needed.
- **ACTION_AVAILABLE** — Requires scanning, auditing, or reading live state, and a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Candidate selection** (`_top_candidates`) uses a lightweight TF-style scoring: it extracts stemmed words from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), scores every tool in `REGISTRY`, and returns the top 8.

**Hardcoded shortcuts** bypass the LLM for known patterns — e.g., prompts mentioning `lesson`, `oom`, `incident`, or `root cause` immediately route to `rag_search`, `read_file`, and `grep_repo`. Confirmation cues (`"yes"`, `"confirm"`, `"go ahead"`) are detected to handle multi-turn tool approval flows.

### sync_rag.py — Vector Index Maintenance

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Incremental updates use a **SHA-256 hash cache** (`~/.cache/raphael_rag_hashes.json`) — only files whose content digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from the index. All text passes through `redact_text()` before indexing to strip secrets.

### history_budget.py & runner.py

`history_budget.py` manages the conversation context window, trimming older messages to stay within the model's token limit. `runner.py` is the final dispatcher — it receives the triage tier, capability gate result, and budgeted context, then routes to the appropriate model endpoint or executes matched tools.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Endpoint | Role |
|---------|----------|------|
| `ROUTER_URL` | `/chat/completions`, `/models` | 3B triage + gate inference |
| `RAG_URL` | `/index` | Qdrant vector store |
| `WIKI_HOST` | SSH (port 22) | OtterWiki doc retrieval |

`ROUTER_URL` and `RAG_URL` are defined in `config.py`. The router model is auto-discovered at runtime via `GET /models`; if the call fails, it falls back to `qwen2.5-3b-instruct`.

### Wiki Planner Integration

`_wiki_planner.py` defines which source files feed each wiki page and which files trigger regeneration. The architecture page (`architecture/02-rag-and-triage.md`) watches:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

Changes to any of these files trigger a wiki regeneration cycle, keeping documentation in sync with code.

### Execution Flow

1. User prompt arrives at `runner.py`.
2. `router_triage.py` classifies tier (CHAT/CODE/STRATEGY).
3. `capability_gate.py` evaluates intent and selects candidate tools.
4. `history_budget.py` trims context to fit token limits.
5. Runner dispatches to the target model or executes tools.
6. If `rag_search` is invoked, Qdrant returns relevant chunks from the index maintained by `sync_rag.py`.

The entire Tier-0 pipeline runs on the **control plane** node, keeping the 3B model's VRAM footprint minimal and isolated from heavier reasoning workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on separate GPU memory from large ones. |
| **RAG** | Retrieval-Augmented Generation

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:11 PM EST.*
