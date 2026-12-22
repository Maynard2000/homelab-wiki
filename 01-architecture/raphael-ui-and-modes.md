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

**Agent mode** (default) runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating actions require explicit confirmation — the operator must include a confirmation word (`yes`, `confirm`, `proceed`, `@force`, etc.) before the harness executes.

**Brainstorm mode** bypasses the capability gate entirely, setting `gate = {"intent": "REASONING", "matched_tools": [], "mutating": False}`. It applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw mode** clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Selection

The `target_node` parameter routes requests to specific `llama-server` endpoints:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target endpoint (`ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL`). The strategist heuristic (`_needs_strategist()`) auto-escalates to the 35B model when prompts exceed 601 characters, contain `@32b`/`@35b`/`@think` tags, or include trigger keywords like "architect", "refactor", "root cause", "ansible", or "playbook".

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supplies `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal `@property` conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Wizards** (`openWizardModal()`) and **Profiles** (`openProfileModal()`) buttons. Wizards are workflow-driven provisioning tools defined by `WORKFLOW_SPEC` dictionaries (e.g., `provision_pi_netboot.py`). Each wizard declares its `id`, `title`, `category`, `fields` (with types, options, and validation), and a `run(params)` function that executes the provisioning logic — validating hostnames, checking inventory collisions, reserving DHCP leases, and staging PXE boot images.

## 3. Deployment & Wiring

### Backend Entry Point

The FastAPI app (`web.py`) exposes key endpoints:

- `POST /api/chat` — accepts `ChatReq` with `message`, `mode`, `target_node`, `thread_id`.
- `GET /api/nodes` — returns the dynamic node list (built-in + `EXTRA_LLM_NODES`).
- `GET /api/ui/versions` — returns live Git commit metadata (`head` field from `git log -1 --format=%h · %s`).

### FSM Turn Lifecycle

The `harness_fsm.py` module orchestrates each turn via a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, and `tps`. The `_phase_plan()` function evaluates the capability gate (or bypasses it for brainstorm/raw), checks for pending actions requiring confirmation, and routes to the appropriate LLM node. `_commit_turn()` persists the conversation, appends tool receipts, and returns telemetry metrics.

### Frontend Static Assets

Served from `~/lab-runner/static/`:

- `index.html` — PWA shell with `manifest.json`, apple-touch-icon, and `viewport-fit=cover`.
- `raphael.css` — mode-aware custom properties, rounded `.mode-strip` and `.input-dock` (12–14px).
- `app.js` — tab switching, localStorage persistence, pull-to-refresh on Machines tab.
- `wizard_modal.css` — wizard form styling.

The sidebar (`#threadSidebar`) provides thread management, homelab links, daemon status panels, and quick-access buttons for Profile, Wizards, Projects, and Digest.

### Key Ports & Services

The Raphael web app runs as a systemd service on the control node, binding to the homelab LAN. It communicates with `llama-server` instances on compute nodes (`orin-nano`, `z170n`, `agx-orin`) over their respective HTTP endpoints. The PXE host (`PXE_HOST`) is reached via SSH (`SSH_USER` + `SSH_KEY_PATH`) for netboot provisioning workflows.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web application that installs to the home screen and works offline via a manifest and service worker. |
| **PXE** | Preboot Execution Environment — network boot protocol allowing machines to load an OS image without a local disk. |
| **FSM** | Finite State Machine — a computational model that drives the harness through discrete phases (plan → execute → commit). |
| **KV** | Key-Value (cache) — the LLM's attention memory; `kv_prompt_bridge` manages prefix zones and compaction. |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into prompts before LLM inference. |
| **LLM** | Large Language Model — the neural network that generates responses (here, quantized models on edge hardware

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:27 AM EST.*
