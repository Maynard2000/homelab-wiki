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

**Agent (default):** Runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tools require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint (`ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL`). Custom endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the 35B model when: prompt length ≥ 601 characters, explicit `@32b`/`@35b`/`@strategist`/`@think` tags are present, or trigger keywords like `architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, or `systemd` appear.

### Visual Themes

Each mode drives a distinct CSS custom property palette via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser

### Wizards & Profiles

The sidebar exposes **Wizards** (via `openWizardModal()`) and **Profiles** (via `openProfileModal()`) buttons. Wizards are workflow-driven provisioning tools defined by `WORKFLOW_SPEC` dictionaries (e.g., `provision_pi_netboot.py`). Each spec declares `id`, `title`, `category`, `fields` (with types `text`, `select`), and optional `enable_hardware_detect`. The wizard modal renders these fields, collects parameters, and invokes the workflow's `run(params)` function.

The netboot provisioning wizard, for example, validates hostname uniqueness against `inventory.ini`, checks MAC address format, reserves Pi-hole DHCP leases, stages PXE boot files, and auto-enrolls the node upon first boot.

## 3. Deployment & Wiring

### FSM Turn Lifecycle

The `harness_fsm.py` module orchestrates each chat turn through a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, and `tps`. The `_phase_plan()` function evaluates the capability gate (or forces `REASONING` for brainstorm/raw), checks for pending actions requiring confirmation, and routes to the appropriate LLM node.

### Key Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/nodes` | GET | List available LLM targets |
| `/api/ui/versions` | GET | Live Git commit hash + subject |
| `/api/chat` | POST | Main chat (accepts `mode`, `target_node`) |

### Frontend Wiring

- `switchWorkspaceTab(tab)` toggles exclusive tab visibility and hides `.dock-wrap` for Machines/Mailbox.
- `toggleScopePanel()` initializes node channels and 1 Hz telemetry when the Metrics tab opens.
- Pull-to-refresh on the Machines tab uses `#machinesPullHint` with `overscroll-behavior-y: contain` to prevent browser reloads.
- The `#liveCommitBadge` in the HUD header displays the current Git commit via `/api/ui/versions`.
- UI snapshot rollback is housed inside `#settingsMenu` via `ui_version.js`.

### PWA & Mobile

The app ships as a Progressive Web App (`manifest.json`, `icon-192.png`) with `apple-mobile-web-app-capable` and `viewport-fit=cover` meta tags. The sidebar collapses on viewports ≤ 768px via `toggleSidebar()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a model that processes inputs through defined states and transitions; here it governs each chat turn's lifecycle. |
| **KV** | Key-Value — refers to the KV cache in transformer models; "KV prompt bridge" applies structured prefix zones to the prompt. |
| **PWA** | Progressive Web App — a web application that installs like a native app using a manifest and service worker. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network, used in the netboot wizard. |
| **RAG** | Retrieval-Augmented Generation — a technique that injects relevant documents into the prompt context before LLM inference. |
| **TTL** | Time-To-Live — not directly used here, but relevant to DHCP lease durations in provisioning. |
| **HUD** | Heads-Up Display — the persistent header bar showing core status, commit badge, and navigation tabs. |
| **Capability Gate** | A pre-execution check (`evaluate_capability_gate()

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:31 PM EST.*
