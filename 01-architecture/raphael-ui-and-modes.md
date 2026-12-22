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

**Agent (default):** Runs `evaluate_capability_gate()` from `harness_fsm.py`, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `kv_prompt_bridge`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool actions require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools, applying a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is hard-set to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `ansible`, `playbook`, `systemd`), or include `@32b`, `@35b`, `@strategist`, or `@think` tags.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizard system (`wizard_modal.css`) presents structured multi-step forms. The `provision_pi_netboot` wizard, for example, collects hostname, architecture, MAC address, inventory group, and optional IP/serial, then orchestrates PXE staging, Pi-hole DHCP reservation, and Ansible inventory enrollment via SSH to the PXE host.

### Dynamic Custom Endpoints

`config.py` provides `get_extra_llm_nodes()` which parses optional `EXTRA_LLM_NODES` JSON from `.env`, supporting custom `id`, `label`, `url`, `model`, `api_key`, and `max_tokens` fields. These are merged into the `/api/nodes` response and become selectable in the frontend NODE strip.

## 3. Deployment & Wiring

### Turn Lifecycle (`harness_fsm.py`)

Each chat request creates a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, `tps`, and timing. The FSM phases through:

1. **`_phase_plan`** — resolves thread history, checks for pending actions, evaluates the capability gate (or hard-sets REASONING for brainstorm/raw).
2. **Tool execution** — iterates matched tools from `REGISTRY`, tracks `seen_calls` to prevent loops, increments `consecutive_errors` on failure.
3. **`_commit_turn`** — persists history via `append_history()`, sets pending action if staging is needed, computes telemetry metadata (`tok/s`, context usage percentage, elapsed time), and pushes the final payload.

### Key Ports & Services

| Service | Role |
|---------|------|
| `web.py` (FastAPI) | Control plane HTTP server |
| `llama-server` instances | LLM inference endpoints |
| PXE host (`PXE_HOST`) | Netboot provisioning |

### UI Versioning

The `/api/ui/versions` endpoint (backed by `ui_versions.py`) exposes the live Git commit hash and subject line, displayed in the `#liveCommitBadge` pill in the HUD header. The UI snapshot rollback selector lives inside `#settingsMenu`.

### Pull-to-Refresh & Telemetry

The Machines tab uses a touch/click pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads. The Metrics tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **KV** | Key-Value — refers to the KV cache in transformer inference; `kv_prompt_bridge` applies structured prompt prefixes |
| **PXE** | Preboot Execution Environment — network boot protocol used to provision bare-metal nodes |
| **RAG** | Retrieval-Augmented Generation — technique that injects external knowledge into LLM context |
| **TTL** | Time-To-Live — not used here, but commonly seen in cache/DHCP contexts |
| **FSM** | Finite State Machine — the turn lifecycle in `harness_fsm.py` follows discrete phases |
| **HUD** | Heads-Up Display — the persistent header bar showing status, commit, and controls |
| **MAC** | Media Access Control — hardware address used for DHCP reservation and PXE boot targeting |
| **PWA** | Progressive Web App — `index.html` includes a manifest and apple-touch-icon for installability |
| **Capability Gate** | The `evaluate_capability_gate()` function that inspects user intent and decides which tools (if any) to invoke |
| **Staging/Approval** | Safety mechanism where mutating actions are held in a pending state until the operator confirms |
| **Tier Classifier** | `classify_tier()` — auto-selects the smallest capable LLM node when `target_node` is

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:48 PM EST.*
