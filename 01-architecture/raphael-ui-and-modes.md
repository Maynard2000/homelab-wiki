# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The [Raphael](/glossary#raphael) Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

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

**Agent (default):** Runs `evaluate_capability_gate()` against the user prompt, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools, applying a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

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

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the think node when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `playbook`, etc.), or include explicit tags (`@32b`, `@35b`, `@strategist`, `@think`).

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven workflows (e.g., `provision_pi_netboot`) that collect structured parameters, validate inputs (hostname, MAC, IP), and execute multi-step provisioning pipelines including PXE staging, Pi-hole DHCP reservation, and Ansible inventory updates.

## 3. Deployment & Wiring

### Backend Entry Point

The FastAPI app (`web.py`) runs as a systemd service on the lab-runner host. Key API routes:

- `POST /api/chat` — main chat endpoint accepting `message`, `mode`, `target_node`, `thread_id`.
- `GET /api/nodes` — returns available LLM node list.
- `GET /api/ui/versions` — returns live Git commit hash and subject for the `#liveCommitBadge`.

### FSM Turn Lifecycle

Each chat request creates a `TurnState` dataclass (in `harness_fsm.py`) tracking: `task_id`, `op_mode`, `node_sel`, `gate` evaluation results, `tools_ran`, `ctx_used`, `tps`, and `reply`. The `_phase_plan()` function determines whether to invoke tools or respond directly based on mode and gate intent. The `_commit_turn()` function persists history, appends action receipts, and returns telemetry metadata.

### Frontend Static Assets

Served from `/static/` with cache-busting query strings (`raphael.css?v=9`, `wizard_modal.css?v=2`). The PWA manifest (`manifest.json`) and apple-touch-icon enable home-screen installation on mobile. The `viewport-fit=cover` meta tag and `apple-mobile-web-app-status-bar-style` ensure full-bleed rendering on iOS.

### Pull-to-Refresh & Telemetry

The Machines tab uses a touch/click pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser page reloads on swipe. The Metrics tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a model of computation with discrete states and transitions; here used to track each chat turn's lifecycle. |
| **KV** | Key-Value — refers to the KV cache in transformer inference; "four-zone KV prompt prefixes" are structured prompt segments optimized for cache reuse. |
| **PWA** | Progressive Web App — a web application that installs to the home screen and works offline via a manifest and service worker. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network, used in the netboot provisioning wizard. |
| **RAG** | Retrieval-Augmented Generation — a technique that injects relevant documents into the LLM context before generation. |
| **TTL** | Time-To-Live — not directly used here, but relevant to cache/prompt budgeting contexts. |
| **Capability Gate** | A pre-execution check (`evaluate_capability_gate()`) that classifies user intent and determines whether tools should be loaded or blocked. |
| **Staging Gate** | A safety mechanism requiring explicit user confirmation before mutating tools execute. |
| **Tier Classifier** | An automatic routing function (`classify_tier()`) that selects the smallest capable LLM node based on query complexity. |
| **Strategist** | A higher-capacity LLM node (`agx-orin-think`) auto-selected for complex, multi-step, or long prompts. |
| **Thread** | A persistent conversation history identified by `thread_id`, stored server-side and listed in the sidebar. |
| **REGISTRY** | The Python dictionary of all available tools the agent can invoke in agent mode. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:26 AM EST.*
