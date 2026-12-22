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

**Agent (default):** Runs `evaluate_capability_gate()` from `harness_fsm.py`, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `kv_prompt_bridge`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. The gate is hard-set to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / chat |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep |

Selecting a specific node bypasses `classify_tier()` triage and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `ansible`, `playbook`, `systemd`), or include explicit `@32b`/`@35b`/`@strategist`/`@think` tags.

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supplies `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Wizards** (`openWizardModal()`) and **Profiles** (`openProfileModal()`) buttons. Wizards are workflow-driven modals (styled via `wizard_modal.css`) that guide the operator through multi-step provisioning tasks. The `provision_pi_netboot` wizard, for example, collects hostname, MAC address, architecture, inventory group, and optional IP/serial, then stages PXE boot configuration and auto-enrolls the node.

## 3. Deployment & Wiring

### Turn State Machine (`harness_fsm.py`)

Each chat request creates a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate` evaluation, `history`, `tools_ran`, `ctx_used`, and `tps`. The `_phase_plan()` function determines the gate result based on mode and pending actions. The `_commit_turn()` function finalizes the response, appends history, and returns metrics (tokens per second, context usage percentage, elapsed time).

### Key Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /api/chat` | Main chat dispatch (mode + node) |
| `GET /api/nodes` | List available LLM endpoints |
| `GET /api/ui/versions` | Live Git commit hash + subject |

### Frontend Assets

- `static/index.html` — PWA shell with `manifest.json`, apple-touch-icon, and `viewport-fit=cover`.
- `static/raphael.css` — Core styles, mode themes, tab layout.
- `static/app.js` — Tab switching, localStorage persistence, telemetry.
- `static/wizard_modal.css` — Wizard modal styling.
- `static/profiles.css` — Profile panel styling.

The header displays a live commit badge (`#liveCommitBadge`) sourced from `/api/ui/versions`, and the UI snapshot rollback selector lives inside `#settingsMenu`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web application that installs like a native app via a manifest and service worker. |
| **KV** | Key-Value — refers to the KV cache in transformer inference; "four-zone KV prompt prefixes" are structured prompt segments optimized for cache reuse. |
| **RAG** | Retrieval-Augmented Generation — injecting relevant documents into the prompt context before generation. |
| **PXE** | Preboot Execution Environment — network booting protocol used to provision bare-metal nodes without local media. |
| **TTL** | Time-To-Live — not used here, but commonly a cache expiry duration. |
| **`tok/s`** | Tokens per second — the primary throughput metric for LLM inference speed. |
| **`REGISTRY`** | The Python dictionary of all available tools the agent can invoke (file ops, SSH, Ansible, etc.). |
| **Capability Gate** | A pre-flight check (`evaluate_capability_gate()`) that classifies user intent as `REASONING` or `ACTION_AVAILABLE` and identifies which tools match. |
| **Staging/Approval** | A safety mechanism where mutating tool calls are held until the operator confirms with a keyword. |
| **Tier Classifier** | `classify_tier()` — auto-selects the smallest capable LLM node based on prompt complexity. |
| **`localStorage`** | Browser-side key-value storage used to persist the operator's node and mode selections across sessions. |
| **CSS Custom Properties** | CSS variables (`--var`) that change dynamically when `data-mode` updates, enabling theme switching without page reload. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:08 PM EST.*
