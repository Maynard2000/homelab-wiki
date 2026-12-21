# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The Raphael Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which LLM handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

The backend is a FastAPI application (`web.py`) that receives chat requests containing two orthogonal parameters:

- **`target_node`** — routes to a specific `llama-server` endpoint or lets the tier classifier decide.
- **`mode`** — selects the operating behavior (`agent`, `brainstorm`, or `raw`).

The frontend (`static/index.html`, `app.js`, `raphael.css`) renders a persistent control strip with two selector groups (`NODE` and `MODE`), persisted in `localStorage` under keys `raphael_node` and `raphael_mode`. The `<body>` element carries `data-mode`, which drives CSS custom properties for distinct visual themes per mode.

The workspace is organized into exclusive navigation tabs — **Chat**, **Machines**, and **Mailbox** — toggled via `switchWorkspaceTab()`. Only one tab is visible at a time; the input dock hides when viewing Machines or Mailbox.

## 2. Configuration & Components

### Operating Modes

| Mode | Behavior | Tools | History |
|------|----------|-------|---------|
| `agent` | Full capability gate, staging/approval | Full `REGISTRY` | Persisted |
| `brainstorm` | Lightweight conversational prompt | Disabled | Persisted |
| `raw` | Stateless benchmark, no preamble | Disabled | Cleared |

**Agent (Default):** Runs `evaluate_capability_gate()` to classify intent (`REASONING`, `ACTION_AVAILABLE`). Loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `apply_four_zone_prefix()`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tools require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 601 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `ansible`, `playbook`, `systemd`), or include `@32b`/`@35b`/`@strategist`/`@think` tags.

Custom LLM endpoints are supported via `get_extra_llm_nodes()` in `config.py`, parsing `EXTRA_LLM_NODES` JSON from `.env` with fields: `id`, `label`, `url`, `model`, `api_key`, `max_tokens`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) border chaser.

### Wizards

The sidebar exposes a **Wizards** button that opens `wizard_modal.js`. Wizards are defined as Python workflow specs (e.g., `provision_pi_netboot.py`) with structured fields, validation, and a `run(params)` entry point. The Universal Node Netboot Wizard auto-detects plugged-in hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot.

## 3. Deployment & Wiring

### FSM Turn Lifecycle

The `harness_fsm.py` module manages the finite state machine for each chat turn via the `TurnState` dataclass. Key phases:

1. **Plan** (`_phase_plan`): Resolves thread history, checks for pending actions, evaluates the capability gate (or forces `REASONING` for brainstorm/raw modes).
2. **Execute**: Runs matched tools from `REGISTRY`, tracks `tools_ran`, `seen_calls`, and `consecutive_errors`.
3. **Commit** (`_commit_turn`): Persists history, appends action receipts, computes telemetry (`tps`, `ctx_used`, `ctx_limit`), and pushes async notifications.

### Key Files & Paths

| Component | Path | Purpose |
|-----------|------|---------|
| Backend | `lab-runner/web.py` | FastAPI app, chat endpoint |
| FSM | `lab-runner/harness_fsm.py` | Turn state machine |
| Capability Gate | `lab-runner/capability_gate.py` | Intent classification |
| Tool Registry | `lab-runner/tools/` | `REGISTRY` of all tools |
| Frontend | `lab-runner/static/` | HTML, CSS, JS |
| Wizard Modal | `lab-runner/static/wizard_modal.js` | Wizard UI |
| Netboot Wizard | `lab-runner/workflows/provision_pi_netboot.py` | PXE provisioning |
| Config | `lab-runner/config.py` | Node definitions, env parsing |

### API Endpoints

- `GET /api/nodes` — Lists available LLM nodes (built-in + custom).
- `GET /api/ui/versions` — Returns live Git commit hash and subject for the `#liveCommitBadge`.
- Chat endpoint accepts `ChatReq` with `message`, `mode`, `target_node`, and `thread_id`.

### Header & Settings

The HUD header displays the live Git commit pill (`#liveCommitBadge`) and the UI snapshot rollback selector lives inside `#settingsMenu`. The sidebar provides thread management (`+ New Directive`), Profile, Wizards, and Projects access.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a model that drives each turn through discrete phases (plan → execute → commit). |
| **KV** | Key-Value — refers to the KV cache in transformer inference; `kv_prompt_bridge` applies structured prompt prefixes. |
| **PXE** | Preboot Execution Environment — network boot protocol used by the netboot wizard to stage OS images. |
| **RAG** | Retrieval-Augmented Generation — technique of injecting external knowledge into prompts; disabled in raw mode. |
| **TTL** | Time-To-Live — not directly used here, but relevant to DHCP lease reservations in netboot. |
| **HUD** | Head-Up Display — the persistent header bar showing status, commit info, and navigation. |
| **PWA** | Progressive Web App — `index.html` includes a manifest and apple-touch-icon for installable mobile experience. |
| **MAC** | Media Access Control — hardware address used for DHCP reservation and PXE boot targeting. |
| **Triage

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:31 AM EST.*
