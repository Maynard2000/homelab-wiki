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

**Agent (Default):** Runs `evaluate_capability_gate()` on every turn. If the gate detects a mutating tool intent (`ACTION_AVAILABLE` + `mutating: true`), the harness enforces a staging/approval cycle — the operator must reply with a confirmation word (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution. The full tool catalog (`REGISTRY`) is loaded, four-zone KV prompt prefixes are applied, and conversation history is persisted across turns.

**Brainstorm:** Bypasses the capability gate entirely (`gate = {"intent": "REASONING", "matched_tools": [], "mutating": False}`). All cluster tools are disabled. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps. History is still persisted.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles. This isolates single-turn latency and `tok/s` benchmarks across nodes. The capability gate is also bypassed.

### Compute Node Selection

The `target_node` parameter routes requests to specific `llama-server` endpoints:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target endpoint (`ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL`). The `auto` mode uses the tier classifier, which can escalate to the strategist based on prompt length (≥601 chars) or trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`).

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supports `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizards modal (`wizard_modal.css`) launches structured provisioning workflows. One canonical example is `provision_pi_netboot.py`, which implements the Universal Node Netboot Wizard for Pi and x86 hardware. It accepts fields like `hostname`, `arch` (arm64/x86_64), `mac_address`, `ip_address`, `inventory_group`, and `pi_serial`, then validates inputs, checks for hostname collisions in `inventory.ini`, reserves DHCP via Pi-hole, stages PXE OS images, and auto-enrolls the node upon boot.

## 3. Deployment & Wiring

### Backend Entry Point

The FastAPI app (`web.py`) exposes key endpoints:

- `GET /api/nodes` — returns the full node list (built-in + custom from `config.py`).
- `GET /api/ui/versions` — returns live Git commit metadata (`head` field with hash + subject).
- Chat endpoint — accepts `ChatReq` with `target_node` and `mode` fields.

### FSM & Turn Processing

The `harness_fsm.py` module orchestrates turn execution via the `TurnState` dataclass, which tracks `op_mode`, `node_sel`, `gate` results, `tools_ran`, context usage, and telemetry (`tps`, `ctx_used`). The `_phase_plan()` function branches on `op_mode`:

- `brainstorm`/`raw` → hardcodes `REASONING` intent, no tools.
- `agent` → checks for pending actions (confirmation flow) or runs `evaluate_capability_gate()`.

The `_commit_turn()` function finalizes each turn: it appends history, computes telemetry metadata (tool receipts, tok/s, context utilization), and optionally pushes async notifications.

### Frontend Wiring

The `index.html` shell loads `raphael.css`, `profiles.css`, and `wizard_modal.css`. The sidebar (`#threadSidebar`) provides thread management, workspace navigation, daemon status, and the four tool buttons. The HUD header displays the core orb status, active thread title, and a live commit badge (`#liveCommitBadge`). The `switchWorkspaceTab()` function toggles exclusive tab visibility and hides the input dock for non-chat tabs. The Metrics tab initializes node channels and 1 Hz telemetry on open via `toggleScopePanel()`.

### Pull-to-Refresh & Mobile

The Machines tab uses a touch/click pull-down refresh banner (`#machinesPullHint`) instead of a scan button. `overscroll-behavior-y: contain` prevents browser page reloads on swipe. The app is PWA-capable (`manifest.json`, apple-touch-icon, `viewport-fit=cover`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a computational model that processes inputs through defined states and transitions. |
| **KV** | Key-Value — in this context, KV prompt prefixes are structured prompt zones that prime the LLM with context (system identity, tool schemas, history, current query). |
| **PWA** | Progressive Web App — a web application that installs like a native app using a manifest, service worker, and HTTPS. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network without a local OS. |
| **RAG** | Retrieval-Augmented Generation — a technique that injects relevant documents into the prompt before generation. |
| **TTL** | Time-To-Live — not used here

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:04 AM EST.*
