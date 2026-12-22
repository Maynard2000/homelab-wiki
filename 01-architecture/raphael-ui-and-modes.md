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

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is hard-set to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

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

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`), or include explicit `@32b`, `@35b`, `@strategist`, or `@think` tags.

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supplies `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizard system uses `WORKFLOW_SPEC` dictionaries (e.g., `provision_pi_netboot.py`) that define structured field schemas — hostname, architecture, MAC address, inventory group — rendered as modal forms. Each wizard's `run(params)` function executes the provisioning pipeline (PXE staging, Pi-hole DHCP reservation, Ansible inventory updates) and returns a structured result.

### FSM & Turn Lifecycle

The `harness_fsm.py` module manages the finite state machine for each conversation turn via a `TurnState` dataclass. Key fields include `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, and `tps`. The `_phase_plan()` function determines the gate result based on mode and pending actions, while `_commit_turn()` persists history, appends action receipts, and emits telemetry metrics (tokens-per-second, context utilization percentage).

## 3. Deployment & Wiring

### Ports & Endpoints

The [FastAPI](/06-learning/how-rag-works) app serves the control plane on a single port. Key [API](/glossary#api) routes:

| Route | Method | Purpose |
|-------|--------|---------|
| `/api/chat` | POST | Main chat endpoint (mode + node routing) |
| `/api/nodes` | GET | List available LLM compute nodes |
| `/api/ui/versions` | GET | Live Git commit hash + subject |

### Frontend Assets

Static files are served from `~/lab-runner/static/`:

- `index.html` — PWA shell with manifest, apple-touch-icon, and viewport-fit cover.
- `raphael.css` — Core styles, mode themes, sidebar, workspace tabs.
- `app.js` — Chat logic, tab switching, localStorage persistence.
- `wizard_modal.css` — Modal form styling for wizard workflows.
- `profiles.css` — Profile panel styling.

The PWA manifest (`manifest.json`) and icon (`icon-192.png`) enable home-screen installation on mobile devices.

### Thread Sidebar & Multi-Thread Architecture

The sidebar (`#threadSidebar`) provides multi-thread management with a "+ New Directive" button, active memory thread list (`#threadList`), background daemon status panel (`#daemonsPanelBox`), and homelab quick-links (`#homelabLinksBox`). Threads are resolved via `deps["resolve_thread"]` and persisted through `append_history()`.

### Metrics & Telemetry

The Metrics tab initializes node channels and 1 Hz telemetry polling immediately upon opening via `toggleScopePanel(tab === 'metrics')`. The Machines tab uses a pull-to-refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser page reloads on mobile swipe.

### UI Version Tracking

The `ui_versions.py` module exposes `/api/ui/versions` with a `head` field from `git log -1 --format=%h · %s`. The frontend displays this in the `#liveCommitBadge` pill in the HUD header, and the snapshot rollback selector lives inside `#settingsMenu`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a website installable to a device's home screen, working offline-capable with a manifest and service worker. |
| **PXE** | Preboot Execution Environment — network booting protocol that lets machines load an OS over the network without a local disk. |
| **KV** | Key-Value — in this context, KV prompt prefixes are structured prompt zones that prime the LLM with system context before

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:41 AM EST.*
