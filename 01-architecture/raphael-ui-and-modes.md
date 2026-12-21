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

**Agent mode** (default) runs `evaluate_capability_gate()` against the user's prompt, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `apply_four_zone_prefix()`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation — the operator must include a confirmation word (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution proceeds.

**Brainstorm mode** bypasses the capability gate entirely, setting `gate = {"intent": "REASONING", "matched_tools": [], "mutating": False}`. It applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw mode** clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated and comparable.

### Compute Node Selection

The `target_node` parameter routes requests to specific `llama-server` endpoints:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target endpoint (`ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL`). Custom endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the larger model when: the prompt exceeds 600 characters, contains `@32b`, `@35b`, `@strategist`, or `@think` tags, or includes trigger keywords like "architect", "refactor", "root cause", "ansible", "playbook", or "systemd".

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) border chaser.

### Wizards & Profiles

The sidebar exposes **Wizards** (via `openWizardModal()`) and **Profiles** (via `openProfileModal()`) buttons. Wizards are guided multi-step workflows — for example, `provision_pi_netboot.py` implements a "Universal Node Netboot Wizard" that auto-detects hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls nodes upon boot. Wizard specs define fields (hostname, MAC, architecture, inventory group) and a `run(params)` function that orchestrates the provisioning pipeline.

## 3. Deployment & Wiring

### Backend Entry Point

The FastAPI app in `web.py` exposes key endpoints:

- `POST /api/chat` — accepts `ChatReq` with `message`, `mode`, `target_node`, and `thread_id`.
- `GET /api/nodes` — returns the dynamic node list (built-in + `EXTRA_LLM_NODES`).
- `GET /api/ui/versions` — returns live Git commit metadata (`head` field from `git log -1`).

### Finite State Machine

The `harness_fsm.py` module implements a `TurnState` dataclass tracking the full lifecycle of a chat turn: gate evaluation, history packing, tool execution, context usage, and telemetry. The `_phase_plan()` function branches on `op_mode` — brainstorm/raw skip tool matching, while agent mode evaluates pending actions and confirmation state via `get_pending_action()` and `is_confirmation()`.

### Frontend Structure

`index.html` loads `raphael.css`, `profiles.css`, and `wizard_modal.css`. The app shell contains a collapsible thread sidebar (`#threadSidebar`) with sections for workspace tools, background daemons, and active memory threads. The HUD header displays the live commit badge (`#liveCommitBadge`), core orb status, and the nav-tab strip.

### Pull-to-Refresh & Telemetry

The Machines tab uses a touch/click pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads. The Metrics tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **KV** | Key-Value — refers to the KV cache in transformer inference; "KV prompt prefixes" are structured prompt zones that prime the model's context window. |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into prompts before LLM inference. |
| **PXE** | Preboot Execution Environment — network booting protocol used to provision bare-metal nodes without local media. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network; Pi-hole reserves leases here. |
| **MAC** | Media Access Control — unique hardware address of a network interface, used for DHCP reservations. |
| **FSM** | Finite State Machine — a computational model that drives the harness through discrete phases (plan → tool → commit). |
| **PWA** | Progressive Web App — `index.html` includes a manifest and apple-touch-icon for installable mobile experience. |
| **HUD** | Head-Up Display — the persistent header bar showing status, commit hash, and navigation. |
| **`REGISTRY`** | The Python dictionary of all tools available to the agent in agent mode. |
| **`localStorage`** | Browser-side key-value storage used to persist node/mode selections across sessions. |
| **Staging gate** | A safety mechanism requiring operator confirmation before mutating tools execute. |
| **Tier classifier** | Logic (`classify_t

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:09 PM EST.*
