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

**Agent (default):** Runs `evaluate_capability_gate()` against the user prompt, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `apply_four_zone_prefix()`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / light tasks |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when the prompt exceeds 600 characters, contains `@32b`/`@35b`/`@strategist`/`@think` tags, or matches trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`).

Custom LLM endpoints are supported via `get_extra_llm_nodes()` in `config.py`, parsing `EXTRA_LLM_NODES` JSON from `.env` (fields: `id`, `label`, `url`, `model`, `api_key`, `max_tokens`).

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizards modal (`wizard_modal.css`) launches structured provisioning workflows. The `provision_pi_netboot.py` workflow (`Universal Node Netboot Wizard`) demonstrates the pattern: it accepts fields (hostname, MAC, architecture, inventory group, IP), validates inputs, checks for hostname collisions in `homelab-iac/inventory.ini`, reserves DHCP via Pi-hole, stages PXE boot files, and auto-enrolls the node on first boot.

### FSM Turn Lifecycle

The `harness_fsm.py` module manages each conversation turn through a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate` results, `tools_ran`, `ctx_used`, `tps`, and `reply`. The `_phase_plan()` function determines whether to invoke tools or pass through to the LLM based on mode and gate outcome. `_commit_turn()` persists the exchange to thread history, appends an action receipt if tools ran, and emits telemetry metrics (`tps`, `ctx_used`, `ctx_limit`).

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/chat` | POST | Main chat dispatch |
| `/api/nodes` | GET | List available LLM nodes |
| `/api/ui/versions` | GET | Live git commit metadata |

The FastAPI app serves static files from `/static/` and exposes the API under `/api/`. The `ChatReq` model accepts `message`, `mode`, `target_node`, and `thread_id`.

### Frontend Assets

- `index.html` — PWA shell with manifest, apple-touch-icon, and theme-color `#06080c`.
- `raphael.css` — Core layout, mode themes, `.mode-strip`, `.input-dock` (12–14px border-radius).
- `wizard_modal.css` — Wizard overlay styling.
- `app.js` — Tab switching, localStorage persistence, node/mode selectors.
- `ui_version.js` — Live commit badge (`#liveCommitBadge`) in HUD header.

### Thread Sidebar

The sidebar (`#threadSidebar`) provides multi-thread navigation with sections for workspace tools, background daemons (`#daemonsPanelBox`), and active memory threads (`#threadList`). On mobile (≤768px), the sidebar auto-closes when opening modals. A backdrop overlay (`#sidebarBackdrop`) dismisses on click.

### Pull-to-Refresh & Metrics

The Machines tab uses a touch/click pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads. The Metrics tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web application that installs to the home screen and works offline via a manifest and service worker. |
| **PXE** | Preboot Execution Environment — network boot protocol allowing machines to load an OS without a local disk. |
| **KV** | Key-Value — refers to the KV cache in transformer models; also "KV prompt bridge" for structured prompt zones. |
| **FSM** | Finite State Machine — a computational model that drives the turn lifecycle through discrete phases. |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM prompts with retrieved context from external knowledge. |
| **LLM** | Large Language Model — the AI

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:28 AM EST.*
