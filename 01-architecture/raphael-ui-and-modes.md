# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The [Raphael](/glossary#raphael) Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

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

**Agent (Default):** Runs `evaluate_capability_gate()` to classify the user's intent. If the gate returns `ACTION_AVAILABLE` with `mutating: true`, the harness enforces a staging/approval cycle — the operator must reply with a confirmation word (`yes`, `confirm`, `proceed`, `do it`, `execute`, `approved`, `@force`) before mutating tools fire. The full tool catalog (`REGISTRY`) is loaded, four-zone KV prompt prefixes are applied, and conversation history is persisted across turns.

**Brainstorm:** Disables `evaluate_capability_gate()` entirely and all cluster tools. The gate is hard-coded to `{"intent": "REASONING", "matched_tools": [], "mutating": false}`. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps. History persists so multi-turn ideation works.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles. This isolates single-turn latency and `tok/s` benchmarks across nodes. The gate is also forced to `REASONING`.

### Compute Node Selection

The `target_node` parameter bypasses the automatic tier classifier (`classify_tier()`) and routes directly to a specific `llama-server` endpoint. Available nodes are served via `GET /api/nodes`:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Lightweight triage |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Custom endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supports `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the larger model when it detects complexity signals: explicit `@32b`, `@35b`, `@strategist`, or `@think` tags, prompts ≥ 601 characters, or trigger keywords like `architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, or `systemd`. Tags `@14b` and `@tactician` suppress escalation.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Side Panel

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizards modal (`wizard_modal.css`) launches structured provisioning workflows. The first documented wizard is `provision_pi_netboot` — a Universal Node Netboot Wizard for Pi and x86 hardware that auto-detects plugged-in devices, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot. Its spec defines fields for `role_intent`, `hostname`, `arch` (arm64/x86_64), `inventory_group`, `mac_address`, `ip_address`, and `pi_serial`.

### FSM Turn Lifecycle

The `harness_fsm.py` module manages each conversation turn through a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, `tps`, and `reply`. The `_phase_plan()` function evaluates the gate, checks for pending actions requiring confirmation, and routes accordingly. `_commit_turn()` finalizes the turn by appending history, computing telemetry metadata (tokens-per-second, context usage percentage, tool chain), and optionally pushing async notifications.

## 3. Deployment & Wiring

### Ports & Endpoints

The FastAPI app exposes:

- `POST /chat` — main chat endpoint accepting `ChatReq` with `message`, `mode`, `target_node`, and `thread_id`.
- `GET /api/nodes` — returns the dynamic node list including custom `EXTRA_LLM_NODES`.
- `GET /api/ui/versions` — returns live Git commit metadata (`head` field with short hash and subject).

### Frontend Assets

Static files are served from `~/lab-runner/static/`:

- `index.html` — PWA shell with manifest, apple-touch-icon, and viewport-fit cover.
- `raphael.css` — core styles with mode-driven custom properties.
- `app.js` — control strip logic, tab switching, thread management.
- `wizard_modal.css` — wizard overlay styles.
- `daemons_panel.js` — background daemon status rendering in the sidebar.

### Thread Sidebar

The sidebar (`#threadSidebar`) provides multi-thread navigation under "Active Memory Threads," a "+ New Directive" button, homelab links, workspace/tool shortcuts, and the daemons panel. On mobile (≤ 768 px), the sidebar auto-closes when opening modals.

### Machines Tab

The Machines tab replaces the old "Scan Nodes" button with a touch/click pull-down refresh banner (`#machinesPullHint`). `overscroll-behavior-y: contain` is locked to prevent browser page reloads on swipe.

### Metrics Tab

Opening the Metrics tab triggers `toggleScopePanel(true)`, which initializes node channels and begins 1 Hz telemetry polling immediately.

### Header Commit Pill

The `#liveCommitBadge` in the HUD header displays the live Git commit hash and subject line. The UI snapshot rollback selector lives inside `#settingsMenu`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web application that installs to the home screen, works offline, and uses a manifest for native-like behavior. |
| **PXE** | Preboot Execution Environment — a protocol

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:02 AM EST.*
