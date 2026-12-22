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

In **agent** mode, the harness runs `evaluate_capability_gate()` to classify the user's intent (`REASONING`, `ACTION_AVAILABLE`, etc.), loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `kv_prompt_bridge`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating actions require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm** mode bypasses the capability gate entirely — the gate is hardcoded to `{"intent": "REASONING", "matched_tools": [], "mutating": False}` — and applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw** mode clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated and comparable.

### Compute Node Selection

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain keywords like `architect`, `refactor`, `diagnose`, or `playbook`, or when the user types `@32b`, `@35b`, or `@think`.

Custom LLM endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`, supporting fields: `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Visual Themes

Each mode drives a distinct color scheme via CSS custom properties bound to `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser

### Wizards & Side Panel

The sidebar exposes four tool buttons: **Profile**, **Wizards**, **Projects**, and **Digest**. The Wizards modal (`wizard_modal.css`) launches guided workflows such as `provision_pi_netboot` — a Universal Node Netboot Wizard that auto-detects hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot. Wizard specs define typed fields (text, select), required flags, and optional hardware detection.

## 3. Deployment & Wiring

### Ports & Endpoints

The FastAPI app exposes key routes:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/nodes` | GET | List available LLM nodes |
| `/api/ui/versions` | GET | Live Git commit hash + subject |
| `/api/chat` | POST | Main chat (accepts `mode`, `target_node`) |

### FSM & Turn Lifecycle

The `harness_fsm.py` module orchestrates each turn via a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, and `tps`. The `_phase_plan()` function evaluates the capability gate (or skips it for brainstorm/raw), checks for pending actions requiring confirmation, and routes to the appropriate LLM node. The `_commit_turn()` function persists conversation history, appends action receipts, and returns telemetry metadata (`tps`, `ctx_used`, `ctx_limit`, elapsed time).

### Frontend Assets

Static files are versioned via query strings (`raphael.css?v=9`, `wizard_modal.css?v=2`). The app is PWA-capable with a `manifest.json`, `apple-touch-icon`, and `apple-mobile-web-app-capable` meta tags. The `liveCommitBadge` in the HUD header displays the current Git commit hash and subject line, providing instant visibility into deployed code state.

### Metrics & Telemetry

Opening the **Metrics** tab triggers `toggleScopePanel(true)`, which initializes node channels and begins 1 Hz telemetry polling. The **Machines** tab uses a pull-to-refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser page reloads on mobile swipe.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a model that drives execution through discrete phases (plan → execute → commit) |
| **KV** | Key-Value — refers to the KV cache in transformer models; "four-zone KV prompt prefixes" structures the prompt into system/context/user/assistant zones |
| **PWA** | Progressive Web App — a web app installable to a device's home screen with offline-capable manifest |
| **PXE** | Preboot Execution Environment — network boot protocol used to provision bare-metal nodes without local storage |
| **RAG** | Retrieval-Augmented Generation — technique that injects relevant documents into the prompt before LLM inference |
| **TTL** | Time-To-Live — not directly used here, but relevant to DHCP lease durations in PXE provisioning |
| **HUD** | Heads-Up Display — the persistent header bar showing core status, commit hash, and navigation tabs |
| **Capability Gate** | The `evaluate_capability_gate()` function that classifies user intent and determines whether tools should fire |
| **Staging/Approval** | Safety mechanism in agent mode where mutating actions are held pending explicit user confirmation |
| **Tier Classifier** | Auto-routing logic (`classify_tier()`) that selects the smallest capable LLM node based on query complexity |
| **Conic-Gradient

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:08 AM EST.*
