# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The [Raphael](/glossary#raphael) [Control Plane](/glossary#control-plane) is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

The backend is a FastAPI application (`web.py`) that receives chat requests containing two orthogonal parameters:

- **`target_node`** — routes to a specific `llama-server` endpoint or lets the tier classifier decide (`auto`).
- **`mode`** — selects the operating behavior (`agent`, `brainstorm`, or `raw`).

The frontend (`static/index.html`, `app.js`, `raphael.css`) renders a persistent control strip with two selector groups (`NODE` and `MODE`), persisted in `localStorage` under keys `raphael_node` and `raphael_mode`. The `<body>` element carries `data-mode`, which drives CSS custom properties for distinct visual themes per mode.

The workspace is organized into exclusive navigation tabs — **Chat**, **Machines**, **Mailbox**, and **Metrics** — toggled via `switchWorkspaceTab()`. Only one tab is visible at a time; the input dock hides when viewing Machines or Mailbox.

## 2. Configuration & Components

### Operating Modes

| Mode | Behavior | Tools | History |
|------|----------|-------|---------|
| `agent` | Full capability gate, staging/approval | Full `REGISTRY` | Persisted |
| `brainstorm` | Lightweight conversational prompt | Disabled | Persisted |
| `raw` | Stateless benchmark, no preamble | Disabled | Cleared |

**Agent (default):** Runs `evaluate_capability_gate()` from `harness_fsm.py`, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `kv_prompt_bridge`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating actions require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Skips the capability gate entirely — `gate` is hardcoded to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`), or include explicit tags (`@32b`, `@35b`, `@strategist`, `@think`).

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Visual Themes

Each mode drives a distinct color scheme via CSS custom properties bound to `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) border chaser

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven workflows (e.g., `provision_pi_netboot`) defined by a `WORKFLOW_SPEC` dict with typed fields, validation, and a `run(params)` entry point. The netboot wizard auto-detects hardware, AI-fills naming conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot.

## 3. Deployment & Wiring

### Turn Lifecycle (`harness_fsm.py`)

Each chat request creates a `TurnState` dataclass tracking `task_id`, `thread_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, and `tps`. The FSM progresses through phases:

1. **`_phase_plan`** — resolves thread history, checks for pending actions, evaluates the capability gate (or skips it for brainstorm/raw).
2. **Tool execution** — matched tools from `REGISTRY` run sequentially; results append to `tools_ran`.
3. **`_commit_turn`** — persists the turn to history via `append_history()`, sets any pending action for approval, and returns the final payload with metrics (`tps`, `ctx_used`, `ctx_limit`).

### Key Files

| File | Role |
|------|------|
| `web.py` | FastAPI app, chat endpoint, node routing |
| `harness_fsm.py` | Turn state machine, phase orchestration |
| `capability_gate.py` | Intent classification, tool matching |
| `harness_policy.py` | Staging, confirmation, pending actions |
| `kv_prompt_bridge.py` | Four-zone prefix, telemetry compaction |
| `config.py` | Node URLs, `EXTRA_LLM_NODES`, env parsing |
| `static/app.js` | Frontend logic, tab switching, SSE |
| `static/raphael.css` | Mode themes, layout, animations |

### API Endpoints

- `POST /api/chat` — main chat with `target_node` and `mode` params
- `GET /api/nodes` — dynamic LLM node list
- `GET /api/ui/versions` — live Git commit metadata (`head` field)

### Frontend Persistence

Mode and node selections survive page reloads via `localStorage`. The `switchWorkspaceTab()` function manages exclusive tab visibility and conditionally shows/hides the input dock. The Metrics tab initializes node channels and 1 Hz telemetry on open via `toggleScopePanel()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TLA** | Three-Letter Acronym — shorthand formed from initial letters |
| **KV** | Key-Value — refers to the KV cache in transformer inference |
| **RAG** | Retrieval-Augmented Generation — injecting external docs into prompts |
| **PXE** | Preboot Execution Environment — network boot protocol |
| **SSE** | Server-Sent Events — one-way streaming from server to client |
| **FSM** | Finite State Machine — model with discrete phases and transitions |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IPs on a network |
| **PWA** | Progressive Web App — installable web app with offline support |
| **HUD** | Head-Up Display — overlay UI showing live status information |
| **Capability Gate** | Pre-execution check that classifies intent and matches tools |
| **Staging Gate** | Approval checkpoint requiring confirmation before mutating actions |
| **Four-Zone Prefix** | Structured prompt sections (identity, context, task, constraints) |
| **Tier Classifier** | Auto-routing logic that selects the smallest capable LLM |
| **`tok/s

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:25 PM EST.*
