# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The Raphael Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which LLM handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

The backend is a FastAPI application (`web.py`) that receives chat requests containing two orthogonal parameters:

- **`target_node`** — routes to a specific `llama-server` endpoint or lets the tier classifier decide.
- **`mode`** — selects the operating behavior (`agent`, `brainstorm`, or `raw`).

The frontend (`static/index.html`, `app.js`, `raphael.css`) renders a persistent control strip with two selector groups (`NODE` and `MODE`), persisted in `localStorage` under keys `raphael_node` and `raphael_mode`. The `<body>` element carries `data-mode`, which drives CSS custom properties for distinct visual themes per mode.

The workspace is organized into exclusive navigation tabs — **Chat**, **Machines**, and **Mailbox** — toggled via `switchWorkspaceTab()`. Only one tab is visible at a time; the input dock hides when viewing Machines or Mailbox.

## 2. Configuration & Components

### Operating Modes

| Mode | Behavior | Tools | History |
|------|----------|-------|---------|
| `agent` | Full capability gate, staging/approval | Full `REGISTRY` | Persisted |
| `brainstorm` | Lightweight conversational prompt | Disabled | Persisted |
| `raw` | Stateless benchmark, no preamble | Disabled | Cleared |

**Agent (Default):** Runs `evaluate_capability_gate()` to classify intent (`REASONING`, `ACTION_AVAILABLE`, etc.). If the gate detects a mutating action, the harness enforces a staging/approval cycle — the user must reply with a confirmation word (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution. The full tool catalog (`REGISTRY`) is loaded, four-zone KV prompt prefixes are applied, and conversation history is persisted across turns.

**Brainstorm:** Skips `evaluate_capability_gate()` entirely and disables all cluster tools. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps. History is still persisted so multi-turn ideation works.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles. This isolates single-turn latency and `tok/s` benchmarks across nodes.

### Compute Node Routing

The `target_node` parameter bypasses the default tier classifier (`classify_tier()`) and routes directly to a specific `llama-server` endpoint. Available nodes are served via `GET /api/nodes`:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier general use |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Custom LLM endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supports `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the larger 35B model when: the prompt exceeds 600 characters, contains `@32b`, `@35b`, `@strategist`, or `@think` tags, or matches trigger keywords like `architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, or `systemd`. Explicit `@14b` or `@tactician` tags force the smaller model.

### Visual Themes

Each mode drives a distinct CSS custom-property theme via `document.body.dataset.mode`:

- **Agent:** Static gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + neon purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + deep forest green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes three tool buttons: **Profile** (`openProfileModal()`), **Wizards** (`openWizardModal()`), and **Projects** (`openProjectsModal()`). Wizards are driven by workflow specs (e.g., `provision_pi_netboot.py`) that define fields, validation, and a `run()` function. The netboot wizard auto-detects hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls nodes on boot.

### Header & Commit Badge

The HUD header displays a live Git commit hash and subject line (`#liveCommitBadge`) served from `/api/ui/versions` in `ui_versions.py`. The UI snapshot rollback selector lives inside `#settingsMenu`.

## 3. Deployment & Wiring

### Ports & Endpoints

The FastAPI app serves the frontend at `/` and exposes key API routes:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/nodes` | GET | List available LLM nodes |
| `/api/ui/versions` | GET | Live git commit metadata |
| `/api/chat` | POST | Main chat (mode + node routing) |

### Frontend Static Files

Key static assets: `index.html` (shell), `app.js` (logic), `raphael.css` (themes), `profiles.css`, `wizard_modal.css`, `ui_version.js` (commit badge), `homelab_links.js` (sidebar links), `manifest.json` (PWA manifest). The app is installable as a PWA with `apple-mobile-web-app-capable` and a service worker manifest.

### Thread Sidebar

The sidebar (`#threadSidebar`) manages multi-thread conversations under "Active Memory Threads." Each thread persists independently. The `+ New Directive` button creates a new thread. On mobile (`≤768px`), the sidebar collapses and tool buttons auto-close it before opening modals.

### Finite State Machine

The backend uses `harness_fsm.py` with a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate` results, `tools_ran`, `ctx_used`, `tps`, and `reply`. The `_phase_plan()` function branches on mode: brainstorm/raw skip the capability gate, while agent mode checks for pending actions and confirmation words before proceeding. The `_commit_turn()` function finalizes each turn, appends history, and returns telemetry metadata (tokens/sec, context usage, elapsed time).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a website installable to the home screen with offline capability |
| **PXE** | Preboot Execution Environment — network booting protocol for OS provisioning |
| **KV** | Key-Value — refers to KV cache in LLM inference or KV prompt prefixes for context |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into prompts |
| **TTL** | Time To Live — how long a cached or pending item remains valid |
| **HUD** | Heads-Up Display — the persistent header bar showing status and controls |
| **FSM** | Finite State Machine — a model of computation with defined states and transitions |
| **API** | Application Programming Interface — HTTP endpoints the frontend calls |
| **CSS** | Cascading Style Sheets — the stylesheet language controlling visual appearance |
| **MAC** | Media Access Control — unique hardware address for network interfaces |

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:20 AM EST.*
