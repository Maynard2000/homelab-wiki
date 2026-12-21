# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The Raphael Control Plane is the primary web interface for interacting with the homelab AI harness. It decouples **compute node selection** (which LLM handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

The backend is a FastAPI application (`web.py`) that receives chat requests containing two orthogonal parameters:

- **`target_node`** — routes to a specific `llama-server` endpoint or lets the tier classifier decide.
- **`mode`** — selects the operating behavior (agent, brainstorm, or raw).

The frontend (`static/index.html`, `app.js`, `raphael.css`) renders a persistent control strip with two selector groups (`NODE` and `MODE`), persisted in `localStorage` under keys `raphael_node` and `raphael_mode`. The body element carries `data-mode`, which drives CSS custom properties for distinct visual themes per mode.

The workspace is organized into exclusive navigation tabs — **Chat**, **Machines**, and **Mailbox** — toggled via `switchWorkspaceTab()`. Only one tab is visible at a time; the input dock hides when viewing Machines or Mailbox.

## 2. Configuration & Components

### Operating Modes

| Mode | Behavior | Tools | History |
|------|----------|-------|---------|
| `agent` | Full capability gate, staging/approval | Full `REGISTRY` | Persisted |
| `brainstorm` | Lightweight conversational prompt | Disabled | Persisted |
| `raw` | Stateless benchmark, no preamble | Disabled | Cleared |

**Agent (Default):** Runs `evaluate_capability_gate()` to classify intent (`REASONING`, `ACTION_AVAILABLE`, etc.), loads the full tool catalog, applies four-zone KV prompt prefixes via `apply_four_zone_prefix()`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating actions require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Disables the capability gate and all cluster tools. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles. This isolates single-turn latency and `tok/s` benchmarks across nodes.

### Compute Node Selection

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / light tasks |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Selecting a specific node bypasses `classify_tier()` triage and routes directly to the target `llama-server` endpoint. Additional custom endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the larger model when: the prompt exceeds 600 characters, contains `@32b`/`@35b`/`@strategist`/`@think` tags, or includes trigger keywords like "architect", "refactor", "diagnose", "root cause", "ansible", "playbook", or "systemd".

### Visual Themes

Each mode applies a distinct color scheme via CSS custom properties bound to `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) border chaser

### Wizards

The sidebar exposes a **Wizards** button that opens `openWizardModal()`. Wizards are workflow-driven provisioning tools defined by `WORKFLOW_SPEC` dictionaries. The current wizard — **Universal Node Netboot Wizard (Pi & x86)** — automates hardware detection, AI-assisted naming/IP conventions, Pi-hole DHCP reservation, PXE OS staging, and auto-enrollment on boot.

## 3. Deployment & Wiring

### Ports & Endpoints

The FastAPI harness exposes:

- `GET /api/nodes` — returns the available LLM node list (built-in + custom from `.env`).
- `GET /api/ui/versions` — returns live Git commit metadata (`head` field with hash and subject).
- Chat endpoint accepts `ChatReq` with fields `message`, `mode`, `target_node`, and `thread_id`.

### Frontend Assets

| File | Purpose |
|------|---------|
| `static/index.html` | SPA shell, sidebar, tabs, mode strip |
| `static/app.js` | Tab switching, mode/node persistence, chat logic |
| `static/raphael.css` | Theme variables, layout, border animations |
| `static/wizard_modal.css` | Wizard modal styling |
| `static/ui_version.js` | Commit badge, snapshot rollback menu |

### Netboot Wizard Workflow

The `provision_pi_netboot.py` workflow executes these steps:

1. Validates hostname and MAC address format.
2. Checks for hostname collisions in `~/homelab-iac/inventory.ini`.
3. Reserves a static IP via Pi-hole (or auto-picks a free address).
4. Stages PXE boot files via SSH to the PXE host (`PXE_HOST` from `config.py`).
5. Writes enrollment data to `.pending_nodes.json` for auto-enrollment on first boot.

The workflow uses `SSH_KEY_PATH`, `SSH_USER`, and `PXE_HOST` from `config.py` for remote execution. Hardware detection is enabled (`enable_hardware_detect: True`) to auto-populate MAC addresses and Pi serial numbers.

### Harness FSM Integration

The `harness_fsm.py` module manages turn state through `TurnState`, which tracks `op_mode`, `node_sel`, gate results, tool execution history, context usage, and telemetry. The `_phase_plan()` function branches on `op_mode` to determine whether to run the capability gate or force reasoning-only mode.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PXE** | Preboot Execution Environment — network boot protocol allowing machines to load an OS without a local disk |
| **SPI** | Service Provider Interface (here: the FastAPI endpoint layer) |
| **KV** | Key-Value (prompt prefix zones that prime the LLM context) |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into prompts |
| **FSM** | Finite State Machine — the harness tracks turn phases as discrete states |
| **MAC** | Media Access Control address — unique hardware identifier for network interfaces |
| **TFTP** | Trivial File Transfer Protocol — simple protocol used by PXE to transfer boot files |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses on the network |
| **SPA** | Single-Page Application — the frontend loads once and updates dynamically |
| **HUD** | Heads-Up Display — the persistent header bar showing status and controls |
| **tok/s** | Tokens per second — LLM inference throughput metric |
| **SPI** | (context) The `/api/*` REST endpoints exposed by the FastAPI backend |
| **IaC** | Infrastructure as Code — Ansible inventory and playbooks managing lab nodes |
| **PWA** | Progressive Web App — indicated by `manifest.json`

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:08 AM EST.*
