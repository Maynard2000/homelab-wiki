# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The Raphael Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

The backend is a FastAPI application (`web.py`) that receives chat requests containing two orthogonal parameters:

- **`target_node`** — routes to a specific `llama-server` endpoint or lets the tier classifier decide.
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

In **agent** mode, the harness runs `evaluate_capability_gate()` on every turn, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit operator confirmation via keywords (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm** mode bypasses the capability gate entirely, disabling all cluster tools and applying a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw** mode clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated and comparable.

### Compute Node Selection

The `target_node` parameter routes requests to specific `llama-server` endpoints:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / lightweight |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Selecting a specific node bypasses `orin-nano` tier triage (`classify_tier()`) and routes directly to the target endpoint. The `_needs_strategist()` function can also auto-escalate to the 35B node based on prompt length (≥601 chars) or trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`).

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON definitions in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. These support custom `id`, `label`, `url`, `model`, `api_key`, and `max_tokens` fields, exposed through `GET /api/nodes`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Wizards** (via `openWizardModal()`) and **Profiles** (via `openProfileModal()`) buttons. Wizards are structured workflows with typed fields, validation, and automated execution. The `provision_pi_netboot` wizard, for example, auto-detects plugged-in hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls nodes upon boot. Wizard specs define `id`, `title`, `category`, `description`, `enable_hardware_detect`, and a `fields` array with name, label, type, options, and validation constraints.

### FSM Turn Lifecycle

The `harness_fsm.py` module implements a finite state machine via `TurnState`, tracking `task_id`, `op_mode`, `node_sel`, `gate` results, `tools_ran`, `ctx_used`, `tps`, and telemetry. The `_phase_plan()` function evaluates the capability gate, resolves pending actions, and determines whether to proceed with tool execution or return a reasoning-only response. The `_commit_turn()` function finalizes the turn, appends history, and emits metrics (`tps`, `ctx_used`, `ctx_limit`).

## 3. Deployment & Wiring

### Ports & Endpoints

The FastAPI backend serves the frontend at `/static/` and exposes REST endpoints including `GET /api/nodes` (dynamic LLM node list), `GET /api/ui/versions` (live Git commit metadata), and the primary chat endpoint accepting `ChatReq` payloads with `message`, `mode`, `target_node`, and `thread_id` fields.

### Frontend Structure

The `index.html` loads `raphael.css`, `profiles.css`, and `wizard_modal.css`. The app shell contains a collapsible thread sidebar (`#threadSidebar`) with sections for workspace tools, background daemons, and active memory threads. The main workspace area holds the HUD header (with `#liveCommitBadge` showing Git hash), navigation tabs, and the active tab panel.

### Pull-to-Refresh & Telemetry

The Machines tab uses a touch/click pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser page reloads on swipe. The Metrics tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel(tab === 'metrics')`.

### Settings & Snapshots

The UI snapshot rollback selector lives inside `#settingsMenu`, and the live Git commit hash/subject displays in the upper-left HUD header via `#liveCommitBadge`, populated from `/api/ui/versions`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a computational model that moves through defined states based on inputs and transitions. |
| **KV** | Key-Value — in this context, KV prompt prefixes that structure the system prompt into zones (identity, context, tools, instructions). |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network without a local OS. |
| **RAG** | Retrieval-Augmented Generation — a technique that injects relevant documents into the LLM context before generation. |
| **TTL** | Time-To-Live — not used here, but commonly a duration after which data expires. |
| **HUD** | Head-Up Display — the persistent header bar showing status, commit info, and controls. |
| **LLM** | Large Language Model — the AI model (e.g., 3B, 7B, 35B parameter models) that generates responses. |
| **PWA** | Progressive Web App — indicated by `manifest.json` and apple-mobile-web-app meta tags, enabling install-to-home-screen. |
| **Capability Gate** | A pre-execution check that

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:09 AM EST.*
