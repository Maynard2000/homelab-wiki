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

**Agent (Default):** Runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY` from `tools.py`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation — the operator must include one of the confirmation words (`yes`, `confirm`, `proceed`, `go ahead`, `do it`, `execute`, `approved`, `@force`) before execution proceeds.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. The gate is short-circuited to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `target_node` parameter selects which LLM endpoint handles inference:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Lightweight triage |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist/deep-think |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The strategist routing logic (`_needs_strategist()`) triggers on `@32b`, `@35b`, `@strategist`, `@think` tags, prompts ≥601 characters, or trigger keywords like "architect", "refactor", "diagnose", "root cause", "ansible", "playbook", "systemd".

Custom LLM endpoints are supported via `get_extra_llm_nodes()` in `config.py`, which parses `EXTRA_LLM_NODES` JSON from `.env` (supporting custom `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`). These are exposed dynamically through `GET /api/nodes`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`).
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Wizards** (`openWizardModal()`) and **Profiles** (`openProfileModal()`) buttons. Wizards are guided multi-step workflows — for example, `provision_pi_netboot.py` implements a "Universal Node Netboot Wizard" that auto-detects hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot. Wizard specs define fields (hostname, MAC, architecture, inventory group) with validation and optional AI pre-fill.

## 3. Deployment & Wiring

### FSM Turn Lifecycle

The `harness_fsm.py` module orchestrates each chat turn through a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, and `tps`. The `_phase_plan()` function evaluates the capability gate (or short-circuits for brainstorm/raw), checks for pending actions requiring confirmation, and routes to the appropriate LLM node.

### Ports & Endpoints

- `GET /api/nodes` — returns the full node list (built-in + custom from `.env`).
- `GET /api/ui/versions` — returns live Git commit metadata (`head` field with hash + subject).
- Chat requests POST to the main endpoint with `target_node` and `mode` parameters.

### Frontend Assets

- `static/index.html` — PWA-enabled shell with `manifest.json`, apple-touch-icon, and `viewport-fit=cover`.
- `static/raphael.css` — mode-themed custom properties, rounded `.mode-strip` and `.input-dock` (12–14px corners).
- `static/wizard_modal.css` — wizard overlay styling.
- `ui_version.js` — renders `#liveCommitBadge` in the HUD header.

### Thread Sidebar

The sidebar (`#threadSidebar`) provides: **+ New Directive** button, workspace/tool shortcuts (Profile, Wizards, Projects, Digest), background daemon status panel (`#daemonsPanelBox`), and active memory thread list (`#threadList`). On mobile (≤768px), opening a modal auto-collapses the sidebar.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a model that drives each turn through discrete phases (plan → execute → commit). |
| **KV** | Key-Value — refers to the KV cache in transformer inference; "KV prompt bridge" applies structured prefixes to optimize context. |
| **PWA** | Progressive Web App — a web app installable to the home screen with offline capabilities (manifest, service worker). |
| **PXE** | Preboot Execution Environment — network boot protocol used by the netboot wizard to install OS on bare-metal nodes. |
| **RAG** | Retrieval-Augmented Generation — technique that injects relevant documents into the LLM context before generation. |
| **TTL** | Time-To-Live — not directly used here, but relevant to DHCP lease durations in the netboot wizard. |
| **HUD** | Head-Up Display — the top header bar showing core status, commit badge, and navigation tabs. |
| **`REGISTRY`** | The Python dict of all available tools the agent can invoke (defined in `tools.py`). |
| **Capability Gate** | A function (`evaluate_capability_gate()`) that classifies user intent and determines whether tools should be offered or executed. |
| **Staging/Approval

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:30 AM EST.*
