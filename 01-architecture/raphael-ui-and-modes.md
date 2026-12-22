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

**Agent (default):** Runs `evaluate_capability_gate()` from `harness_fsm.py`, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation — the operator must include a confirmation word (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution proceeds.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label |
|---------|-------|
| `auto` | Auto (tier classifier) |
| `orin-nano` | Nano (3B) |
| `z170n` | 1080 Ti (7B) |
| `agx-orin` | AGX Orin (35B) |
| `agx-orin-think` | AGX Think |

Selecting a specific node bypasses `orin-nano` tier triage (`classify_tier()`) and routes directly to the target `llama-server` endpoint. Custom endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the larger model when: the prompt exceeds 600 characters, contains `@32b`/`@35b`/`@strategist`/`@think` tags, or matches trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`). Tags `@14b` and `@tactician` explicitly prevent escalation.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) border chaser

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizards modal (`wizard_modal.css`) launches structured provisioning workflows. The `provision_pi_netboot.py` workflow spec defines a Universal Node Netboot Wizard (Pi & x86) with fields for hostname, architecture, MAC address, IP reservation, and Ansible inventory group. It validates inputs, checks for hostname collisions in `inventory.ini`, reserves DHCP via Pi-hole, stages PXE OS images, and auto-enrolls upon boot.

## 3. Deployment & Wiring

### Turn Lifecycle (`harness_fsm.py`)

Each chat request creates a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate` evaluation, `tools_ran`, `ctx_used`, and `tps`. The `_phase_plan()` function determines the gate result based on mode and pending actions. The `_commit_turn()` function persists the exchange to thread history, appends an action receipt if tools ran, and returns telemetry metadata (tokens/sec, context usage percentage, elapsed time).

### Key Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /api/chat` | Main chat dispatch (mode + node) |
| `GET /api/nodes` | List available LLM targets |
| `GET /api/ui/versions` | Live Git commit hash + subject |

### Frontend Wiring

The `index.html` loads `raphael.css`, `profiles.css`, and `wizard_modal.css`. The HUD header displays a live commit badge (`#liveCommitBadge`) and core state pill. The sidebar (`#threadSidebar`) lists active memory threads, background daemons, and workspace tools. The `switchWorkspaceTab()` function toggles exclusive tab visibility and hides the input dock for non-chat tabs. The Metrics tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.

### PWA Support

The app ships as a Progressive Web App with `manifest.json`, `apple-mobile-web-app-capable`, and a 192px icon. The `viewport-fit=cover` meta tag and `overscroll-behavior-y: contain` prevent browser page reloads on mobile swipe gestures.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web application that installs like a native app via a manifest and service worker |
| **KV** | Key-Value — refers to the KV cache in transformer inference; `kv_prompt_bridge` manages prompt structure for cache efficiency |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into prompts before LLM inference |
| **PXE** | Preboot Execution Environment — network booting protocol used to provision nodes without local media |
| **TTL** | Time-To-Live — not used here, but generally a TTL value controls cache expiry |
| **HUD** | Heads-Up Display — the persistent header bar showing status, commit info, and controls |
| **CSS** | Cascading Style Sheets — the styling language driving Raphael's visual themes |
| **API** | Application Programming Interface — the HTTP endpoints the frontend calls on the FastAPI backend |
| **LLM** | Large Language Model — the AI models served by `llama-server` instances across nodes |
| **Pill** | A small rounded UI badge element (e.g., commit pill, state pill) |
| **Dock** | The input area at the bottom of the chat tab where the operator types messages |
| **Gate** | The capability gate — a decision function that determines whether a request triggers tool execution or pure reasoning |
| **Staging** | A safety mechanism where mutating actions are prepared but

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:02 PM EST.*
