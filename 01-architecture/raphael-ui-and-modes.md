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

**Agent (default):** Runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY` from `tools.py`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Bypasses the capability gate entirely — the gate is hard-coded to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. All cluster tools are disabled. The system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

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

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint (`ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL`). Custom endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Escalation

The `_needs_strategist()` function auto-escalates to the 35B model when: the prompt exceeds 600 characters, contains trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`), or explicit tags like `@32b`, `@35b`, `@strategist`, `@think` are present. Tags `@14b` and `@tactician` suppress escalation.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) border chaser.

### Wizards & Profiles

The sidebar exposes **Wizards** (`openWizardModal()`) and **Profiles** (`openProfileModal()`) buttons. Wizards are workflow-driven modals backed by `WORKFLOW_SPEC` definitions (e.g., `provision_pi_netboot.py`). Each spec declares fields, validation rules, and a `run(params)` entry point that orchestrates multi-step infrastructure tasks — PXE staging, DHCP reservation, Ansible inventory updates — through SSH to the PXE host.

## 3. Deployment & Wiring

### FSM Turn Lifecycle

The `harness_fsm.py` module implements a finite state machine via `TurnState` dataclass. Each chat request creates a `TurnState` carrying `op_mode`, `node_sel`, `gate`, `history`, and telemetry fields (`tps`, `ctx_used`, `consecutive_errors`). The `_phase_plan()` function branches on mode:

- `brainstorm`/`raw` → hard-coded reasoning gate, no tool dispatch.
- `agent` → checks for pending actions (confirmation flow), then runs `evaluate_capability_gate()` to match tools from `REGISTRY`.

After execution, `_commit_turn()` persists the conversation, appends an action receipt if tools ran, and returns metrics (tokens/sec, context usage percentage, elapsed time).

### Key Files & Paths

| Component | Path |
|-----------|------|
| FastAPI backend | `~/lab-runner/web.py` |
| FSM engine | `~/lab-runner/harness_fsm.py` |
| Capability gate | `~/lab-runner/capability_gate.py` |
| Tool registry | `~/lab-runner/tools.py` |
| KV prompt bridge | `~/lab-runner/kv_prompt_bridge.py` |
| Frontend HTML | `~/lab-runner/static/index.html` |
| Frontend JS | `~/lab-runner/static/app.js` |
| Stylesheets | `raphael.css`, `profiles.css`, `wizard_modal.css` |
| Node config | `~/lab-runner/config.py` |
| UI versioning | `~/lab-runner/ui_versions.py` |

### API Endpoints

- `GET /api/nodes` — returns available LLM node list (static + dynamic from `.env`).
- `GET /api/ui/versions` — returns UI snapshot history with live Git commit hash (`git log -1 --format=%h · %s`).
- `POST /chat` (via `ChatReq`) — accepts `message`, `target_node`, `mode`, `thread_id`.

### Metrics Tab

Opening the Metrics tab triggers `toggleScopePanel(true)`, which initializes node channels and begins 1 Hz telemetry polling. The Machines tab uses a pull-to-refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reload on mobile swipe.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a computational model that moves through defined states based on inputs; here it governs each chat turn's lifecycle. |
| **KV** | Key-Value — refers to the KV cache in transformer inference; "KV prompt bridge" applies structured prefixes that the model's attention mechanism reads. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the prompt to ground the LLM's response. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network, used here to netboot new homelab nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-23 03:25 PM EST.*
