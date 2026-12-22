# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The Raphael Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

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

**Agent (default):** Runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY` from `tools.py`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `ansible`, `playbook`, `systemd`), or include explicit `@32b`/`@35b`/`@strategist`/`@think` tags.

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supports `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizard system uses `WORKFLOW_SPEC` dictionaries (e.g., `provision_pi_netboot.py`) that define structured parameter forms with fields, validation, and a `run(params)` entry point. The Universal Node Netboot Wizard auto-detects hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot.

## 3. Deployment & Wiring

### Turn Lifecycle (`harness_fsm.py`)

The `TurnState` dataclass tracks the full lifecycle of a single request:

| Field | Purpose |
|-------|---------|
| `op_mode` | Active mode (`agent`/`brainstorm`/`raw`) |
| `node_sel` | Selected or `auto` node |
| `gate` | Capability gate result dict |
| `tools_ran` | Ordered list of executed tools |
| `active_ctx_limit` | Context window (default 8192) |
| `tps` | Tokens per second (measured) |

The `_phase_plan()` function evaluates the gate: in `brainstorm`/`raw` modes it forces `REASONING` intent; in `agent` mode it calls `evaluate_capability_gate()` or checks for pending action confirmations. The `_commit_turn()` function persists history, appends tool receipts, and returns telemetry metadata (`tps`, `ctx_used`, `ctx_limit`, elapsed time).

### Key Files

| File | Role |
|------|------|
| `web.py` | FastAPI app, chat endpoint, node routing |
| `harness_fsm.py` | Turn state machine, phase planning |
| `capability_gate.py` | Tool matching, mutation detection |
| `harness_policy.py` | Staging, confirmation, pending actions |
| `kv_prompt_bridge.py` | Four-zone prefix, telemetry compaction |
| `tools.py` | `REGISTRY`, system prompt builder |
| `history_budget.py` | Context packing for token limits |
| `config.py` | Node URLs, `EXTRA_LLM_NODES`, env parsing |
| `ui_versions.py` | `/api/ui/versions`, live git commit |

### Frontend Wiring

The `index.html` loads `raphael.css`, `profiles.css`, and `wizard_modal.css`. The sidebar (`#threadSidebar`) manages multi-thread conversations, daemon status panels, and homelab links. The HUD header displays the live Git commit badge (`#liveCommitBadge`) and core state pill. The `Machines` tab uses a pull-to-refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads on mobile swipe. The `Metrics` tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **KV** | Key-Value — refers to the KV cache in transformer inference; also "KV prompt bridge" for structured prompt zones |
| **LLM** | Large Language Model — the AI model serving inference |
| **PXE** | Preboot Execution Environment — network boot protocol for provisioning bare-metal nodes |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents to ground LLM responses |
| **TTL** | Time-To-Live — not used here, but often paired with cache/DHCP lease contexts |
| **Capability Gate** | A pre-execution check that classifies intent (REASONING

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:40 AM EST.*
