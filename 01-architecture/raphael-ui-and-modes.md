# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The Raphael Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which LLM handles the request) from **operating behavior** (how the harness processes that request), letting the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

The backend is a FastAPI application (`web.py`) that receives chat requests containing two orthogonal parameters:

- **`target_node`** — routes to a specific `llama-server` endpoint or lets the tier classifier decide.
- **`mode`** — selects the operating behavior (`agent`, `brainstorm`, or `raw`).

The frontend (`static/index.html`, `app.js`, `raphael.css`) renders a persistent control strip with two selector groups (`NODE` and `MODE`), persisted in `localStorage` under keys `raphael_node` and `raphael_mode`. The `<body>` element carries `data-mode`, which drives CSS custom properties for distinct visual themes per mode.

The workspace is organized into exclusive navigation tabs — **Chat**, **Machines**, and **Mailbox** — toggled via `switchWorkspaceTab()`. Only one tab is visible at a time; the input dock hides when viewing Machines or Mailbox.

A thread sidebar (`#threadSidebar`) provides multi-thread conversation management, homelab quick-links (`#homelabLinksBox`), and workspace tools (Profile, Wizards, Projects).

## 2. Configuration & Components

### Operating Modes

| Mode | Behavior | Tools | History |
|------|----------|-------|---------|
| `agent` | Full capability gate, staging/approval | Full `REGISTRY` | Persisted |
| `brainstorm` | Lightweight conversational prompt | Disabled | Persisted |
| `raw` | Stateless benchmark, no preamble | Disabled | Cleared |

**Agent (Default):** Runs `evaluate_capability_gate()` to classify intent (`REASONING`, `ACTION_AVAILABLE`, etc.). Loads the full tool catalog from `REGISTRY`, applies four-zone KV prompt prefixes via `apply_four_zone_prefix()`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating actions require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Selection

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label |
|---------|-------|
| `auto` | Auto (tier classifier) |
| `orin-nano` | Nano (3B) |
| `z170n` | 1080 Ti (7B) |
| `agx-orin` | AGX Orin (35B) |
| `agx-orin-think` | AGX Think |

Selecting a specific node bypasses `classify_tier()` triage and routes directly to the target `llama-server` endpoint. Custom endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the larger model when: the prompt exceeds 600 characters, contains trigger keywords (`architect`, `refactor`, `diagnose`, `ansible`, `playbook`, etc.), or explicit tags like `@32b`, `@35b`, `@strategist`, or `@think` are present. Tags `@14b` and `@tactician` force the smaller model.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`).
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Wizards** (`openWizardModal()`) and **Profile** (`openProfileModal()`) buttons. Wizards are workflow-driven provisioning tools (e.g., `provision_pi_netboot`) with structured field definitions, hardware auto-detection, and Ansible inventory integration. Profiles allow the operator to save and switch between persona configurations.

## 3. Deployment & Wiring

### Turn Lifecycle (FSM)

The `harness_fsm.py` module implements a finite state machine via `TurnState`. Each turn flows through:

1. **Plan Phase** (`_phase_plan`): Resolves thread history, checks for pending actions, evaluates the capability gate (skipped for `brainstorm`/`raw`).
2. **Execution:** Routes to the selected LLM node, runs any matched tools from `REGISTRY`, tracks `tools_ran`, `consecutive_errors`, and context usage.
3. **Commit** (`_commit_turn`): Persists the turn to thread history via `append_history()`, sets any pending action for approval, and returns a payload with `reply`, `meta` (tool chain, `tok/s`, context usage, elapsed time), and `metrics`.

### Key Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /chat` | Main chat turn (mode + node routing) |
| `GET /api/nodes` | List available LLM endpoints |
| `GET /api/ui/versions` | Live git commit hash + subject |

### Frontend Wiring

- `app.js` manages thread switching, mode/node persistence, and tab visibility.
- `ui_version.js` displays the live git commit badge (`#liveCommitBadge`) and hosts the UI snapshot rollback selector inside `#settingsMenu`.
- `homelab_links.js` populates the sidebar quick-links box.
- `raphael.css` and `wizard_modal.css` provide mode-aware theming and wizard modal styling.

### Static Assets & Versioning

CSS and JS files use query-string cache busting (e.g., `?v=9`). The `manifest.json` and `icon-192.png` enable PWA installation on mobile devices.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a computational model that processes inputs through defined states and transitions. |
| **KV** | Key-Value — refers to the KV cache in transformer models; "KV prompt prefixes" are structured prompt zones that prime the model's cached context. |
| **PWA** | Progressive Web App — a web application that installs to a device's home screen and works offline via a manifest and service worker. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network, used in the netboot provisioning wizard. |
| **RAG** | Retrieval-Augmented Generation — a technique that injects relevant documents into the prompt context before the LLM generates a response. |
| **TTL** | Time To Live — not directly used here, but relevant to cache-busting query strings that force browsers to re-fetch assets. |
| **TLA** | Three-Letter Acronym — the format used in this learning corner. |
| **`REGISTRY`** | The Python dictionary of all available tools the agent can invoke, defined in `tools.py`. |
| **`TurnState`** | A dataclass tracking all mutable state for a single conversation turn (mode, node, gate result, tools run, context usage). |
| **Capability Gate** | A classifier (`evaluate_capability_gate()`) that determines whether a user message requires tool execution or is pure reasoning. |
| **Staging

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:19 AM EST.*
