# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The Raphael [Control Plane](/glossary#control-plane) is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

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

**Agent (default):** Runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY` from `tools.py`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation — the operator must include a confirmation word (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Lightweight triage |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint (`ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL`). Custom endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Routing

The `_needs_strategist()` function auto-escalates prompts to the 35B model when: the prompt is ≥601 characters, contains `@32b`/`@35b`/`@strategist`/`@think` tags, or includes trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`). Tags `@14b` or `@tactician` force the smaller model.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) border chaser

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven workflows (e.g., `provision_pi_netboot.py`) that collect structured parameters — hostname, MAC address, architecture, inventory group — then execute multi-step provisioning (PXE staging, Pi-hole DHCP reservation, Ansible inventory update). Each wizard defines a `WORKFLOW_SPEC` with typed fields, validation, and a `run(params)` entry point.

## 3. Deployment & Wiring

### Turn State Machine

The `harness_fsm.py` module orchestrates each request through a `TurnState` dataclass tracking: `task_id`, `op_mode`, `node_sel`, `gate` evaluation, `history`, `tools_ran`, `ctx_used`, `tps`, and timing. The `_phase_plan()` function resolves the capability gate and pending actions before dispatching to the selected LLM node.

### API Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /api/chat` | Main chat dispatch (mode + node) |
| `GET /api/nodes` | Lists available LLM nodes |
| `GET /api/ui/versions` | Live Git commit metadata |

### Frontend Assets

- `static/index.html` — PWA shell with manifest, apple-touch-icon, viewport-fit=cover
- `static/raphael.css` — Core styles, mode themes, tab layout
- `static/app.js` — Tab switching, localStorage persistence, thread management
- `static/wizard_modal.css` — Wizard modal styling
- `static/profiles.css` — Profile panel styles

### Sidebar Architecture

The thread sidebar (`#threadSidebar`) provides: new directive creation, homelab links, workspace/tool navigation (Profile, Wizards, Projects, Digest), background daemon status (`#daemonsPanelBox`), and active memory thread list. On mobile (≤768px), the sidebar auto-closes when opening modals.

### Header & HUD

The HUD header displays: sidebar toggle, core orb status indicator (`#coreOrb`), active thread title, live Git commit badge (`#liveCommitBadge`), and the nav tab strip. The commit badge pulls from `/api/ui/versions` showing `git log -1 --format=%h · %s`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web application that installs like a native app via manifest and service worker |
| **LLM** | Large Language Model — the AI model that generates responses |
| **KV** | Key-Value — refers to the KV cache in transformer inference; also "KV prompt bridge" for structured prompt zones |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into prompts before LLM inference |
| **PXE** | Preboot Execution Environment — network booting protocol for provisioning machines without local storage |
| **TTL** | Time-To-Live — not used here, but PXE DHCP reservations use static leases |
| **HUD** | Heads-Up Display — the persistent header bar showing status and controls |
| **CSS** | Cascading Style Sheets — the styling language controlling visual themes |
| **API** | Application Programming Interface — the HTTP endpoints the frontend calls |
| **FastAPI** | Python web framework used for the backend server |
| **`tok/s`** | Tokens per second — the throughput metric for LLM inference speed |
| **Capability Gate** | The `evaluate_capability_gate()` function that determines whether a request needs tools, which tools,

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:03 AM EST.*
