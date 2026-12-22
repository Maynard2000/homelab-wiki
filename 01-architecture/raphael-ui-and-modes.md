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

**Agent mode** (default) runs `evaluate_capability_gate()` against the user's query, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation via keywords (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm mode** bypasses the capability gate entirely, setting `gate = {"intent": "REASONING", "matched_tools": [], "mutating": False}`. It applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw mode** clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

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

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal `@property` conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizard system uses `WORKFLOW_SPEC` dictionaries (e.g., `provision_pi_netboot`) that define structured field schemas — hostname, architecture, MAC address, inventory group — rendered as modal forms. Each wizard's `run(params)` function executes the provisioning logic (PXE staging, Pi-hole DHCP reservation, Ansible inventory updates) and returns a structured result.

### Finite State Machine (`harness_fsm.py`)

The `TurnState` dataclass tracks per-turn metadata: `task_id`, `op_mode`, `node_sel`, `gate` dict, `tools_ran` list, `ctx_used`, `tps`, and `reply`. The `_phase_plan()` function reads thread history, checks for pending actions, and applies mode-specific gate logic. The `_commit_turn()` function persists the conversation, appends tool action receipts, and emits telemetry metrics (`tps`, `ctx_used`, `ctx_limit`).

## 3. Deployment & Wiring

### Ports & Endpoints

The FastAPI app serves the frontend at `/` and exposes REST endpoints:

- `GET /api/nodes` — dynamic LLM node list (built-in + `EXTRA_LLM_NODES` from `.env`).
- `GET /api/ui/versions` — live Git commit hash and subject for the HUD badge.
- `POST /chat` — primary chat endpoint accepting `ChatReq` with `target_node` and `mode` fields.

### Environment Configuration

Custom LLM endpoints are defined via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supports `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Frontend Assets

Static files are versioned via query strings (`raphael.css?v=9`, `wizard_modal.css?v=2`). The PWA manifest (`manifest.json`) and Apple touch icon enable home-screen installation on mobile. The `viewport-fit=cover` meta tag and `apple-mobile-web-app-status-bar-style: black-translucent` ensure full-bleed rendering on iOS.

### Pull-to-Refresh & Telemetry

The Machines tab uses a touch/click pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser page reloads. The Metrics tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel(tab === 'metrics')`.

### UI Versioning & Rollback

The `ui_versions.py` module exposes `/api/ui/versions` with `head` metadata (`git log -1 --format=%h · %s`). The live commit badge (`#liveCommitBadge`) displays in the upper-left HUD header. The UI snapshot rollback selector lives inside `#settingsMenu`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into LLM context before generation. |
| **KV** | Key-Value — refers to the KV cache in transformer inference, or the four-zone KV prompt prefix system. |
| **PXE** | Preboot Execution Environment — network booting protocol used to provision nodes without local media. |
| **PWA** | Progressive Web App — a web app installable to a device's home screen with offline/native-like capabilities. |
| **HUD** | Heads-Up Display — the persistent header bar showing core status, commit hash, and state pills. |
| **FSM** | Finite State Machine — the `TurnState` lifecycle tracking each chat turn from plan through commit. |
| **MAC** | Media Access Control — unique hardware address used for DHCP reservation and PXE targeting. |
| **TTL** | Time-To-Live — not directly used here, but relevant to DHCP lease durations in PXE provisioning. |
| **`REGISTRY`** | The Python dict

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:08 AM EST.*
