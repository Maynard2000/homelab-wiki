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

**Agent mode** (default) runs `evaluate_capability_gate()` from `harness_fsm.py`, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `kv_prompt_bridge`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tools require explicit confirmation — the operator must include one of the confirmation words (`yes`, `confirm`, `proceed`, `go ahead`, `do it`, `execute`, `approved`, `@force`) before a mutating action fires.

**Brainstorm mode** disables `evaluate_capability_gate()` and all cluster tools, applying a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw mode** clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated. The gate is also forced to `REASONING`.

### Compute Node Routing

The `target_node` parameter selects which LLM endpoint handles the request:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Selecting a specific node bypasses `orin-nano` tier triage (`classify_tier()`) and routes directly to the target `llama-server` endpoint. The strategist heuristic (`_needs_strategist()`) escalates to the 35B model when the prompt exceeds 600 characters, contains `@32b`, `@35b`, `@strategist`, `@think`, or trigger keywords like `architect`, `refactor`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, or `systemd`.

Custom LLM endpoints are supported via `get_extra_llm_nodes()` in `config.py`, which parses `EXTRA_LLM_NODES` JSON from `.env` (fields: `id`, `label`, `url`, `model`, `api_key`, `max_tokens`). These appear dynamically in the node selector via `GET /api/nodes`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal `@property` conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Wizards** (`openWizardModal()`) and **Profiles** (`openProfileModal()`) buttons. Wizards are workflow-driven provisioning tools — for example, `provision_pi_netboot.py` defines a `WORKFLOW_SPEC` with fields for hostname, architecture, MAC address, IP, inventory group, and Pi serial. The wizard validates inputs, checks for hostname collisions in `inventory.ini`, reserves DHCP via Pi-hole, stages PXE boot files, and auto-enrolls the node upon first boot.

The **Projects** modal (`openProjectsModal()`) and **Digest** modal (`openIngestModal()`) provide additional workspace utilities accessible from the sidebar's `WORKSPACE & TOOLS` grid.

## 3. Deployment & Wiring

### Turn Lifecycle (harness_fsm.py)

Each chat request creates a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, `tps`, and timing. The FSM progresses through phases:

1. **`_phase_plan`** — resolves thread history, checks for pending actions, evaluates the capability gate (or forces `REASONING` for brainstorm/raw).
2. **Tool execution** — agent mode may invoke tools from `REGISTRY`, recording each in `st.tools_ran` and `st.seen_calls`.
3. **`_commit_turn`** — appends history, computes telemetry (`tps`, `ctx_used/ctx_limit`), formats the action receipt, and optionally sends a push notification.

### Key Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /api/chat` | Main chat dispatch (mode + node) |
| `GET /api/nodes` | Dynamic LLM node list |
| `GET /api/ui/versions` | Live Git commit hash + subject |

### Frontend Wiring

The `index.html` loads `raphael.css`, `profiles.css`, and `wizard_modal.css`. The HUD header displays the live commit badge (`#liveCommitBadge`), core orb status (`#coreOrb`), and thread title. The sidebar (`#threadSidebar`) lists active memory threads, background daemons (`#daemonsPanelBox`), and homelab links (`#homelabLinksBox`). The `Machines` tab uses a pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads on swipe. The `Metrics` tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **LLM** | Large Language Model — the AI model that generates responses. |
| **KV** | Key-Value — refers to the KV cache in transformer models; also used here for prompt prefix zones. |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into prompts. |
| **PXE** | Preboot Execution Environment — network booting protocol for provisioning bare-metal nodes. |
| **PWA** | Progressive Web App — the control plane uses a manifest and service worker for app-like mobile behavior. |
| **FSM** | Finite State Machine — the turn lifecycle in `harness_fsm.py` follows discrete phases. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 05:28 PM EST.*
