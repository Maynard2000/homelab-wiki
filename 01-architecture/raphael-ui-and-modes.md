# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The Raphael [Control Plane](/glossary#control-plane) is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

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

In **agent** mode, the harness runs `evaluate_capability_gate()` on every turn, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation — the operator must include a confirmation word (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution proceeds.

**Brainstorm** mode disables the capability gate entirely and applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. All cluster tools are disabled.

**Raw** mode clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `target_node` parameter bypasses the tier classifier (`classify_tier()`) when set to a specific node. Available nodes are served by `GET /api/nodes`:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Lightweight triage |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended reasoning |

Custom endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supports `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the larger model when: the prompt exceeds 600 characters, contains `@32b`/`@35b`/`@strategist`/`@think` tags, or includes trigger keywords like `architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, or `systemd`. Tags `@14b` and `@tactician` explicitly suppress escalation.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

| Mode | Primary Color | Accent |
|------|---------------|--------|
| Agent | Gold `#d4af37` | Static theme |
| Brainstorm | Cyan `#00f0ff` | Neon Purple `#b829ff` |
| Raw | Emerald `#10b981` | Deep Forest `#064e3b` |

Brainstorm and Raw modes use sinusoidal `@property` conic-gradient border chasers for animated visual feedback.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizard system uses workflow specs (e.g., `provision_pi_netboot`) that define structured field sets — hostname, architecture, MAC address, inventory group — with validation, AI pre-fill, and PXE staging automation. Each wizard declares its `id`, `title`, `category`, and `fields` array with types (`text`, `select`), defaults, and required flags.

## 3. Deployment & Wiring

### Backend Entry Point

The FastAPI app in `web.py` exposes key endpoints:

- `POST /api/chat` — main chat endpoint accepting `ChatReq` with `target_node`, `mode`, `thread_id`, and message content.
- `GET /api/nodes` — returns the dynamic node list including custom endpoints.
- `GET /api/ui/versions` — serves live Git commit metadata (`head` field from `git log -1 --format=%h · %s`).

### Frontend Stack

| File | Purpose |
|------|---------|
| `index.html` | App shell, sidebar, HUD header, tab nav |
| `app.js` | Tab switching, mode/node persistence, chat logic |
| `raphael.css` | Mode themes, layout, `.mode-strip` styling |
| `wizard_modal.css` | Wizard modal overlay styles |
| `ui_version.js` | Commit badge, snapshot rollback menu |

The HTML loads a PWA manifest (`/static/manifest.json`) and sets `apple-mobile-web-app-capable` for home-screen install. The sidebar (`#threadSidebar`) manages multi-thread conversations, background daemon panels, and homelab links.

### Finite State Machine

The `harness_fsm.py` module implements a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate` results, `tools_ran`, context usage, and telemetry. The `_phase_plan()` function branches on `op_mode`: brainstorm/raw skip the capability gate, while agent mode checks for pending actions and confirmation state before proceeding.

### Key Environment Variables

- `EXTRA_LLM_NODES` — JSON array of custom LLM endpoint definitions.
- `ROUTER_URL`, `Z170N_LLM_URL`, `ORIN_LLM_URL` — base URLs for each compute tier's `llama-server`.
- `SSH_KEY_PATH`, `SSH_USER`, `PXE_HOST` — used by provisioning wizards for PXE automation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a website installable to a device's home screen with offline-capable manifests |
| **KV** | Key-Value — refers to the KV cache in transformer models; "KV prompt prefixes" are structured prompt zones |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into prompts before LLM inference |
| **PXE** | Preboot Execution Environment — network-booting machines without local storage via TFTP/DHCP |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used during PXE boot to deliver OS images |
| **MAC** | Media Access Control — unique hardware address assigned to network interfaces |
| **HUD** | Heads-Up Display — the persistent header bar showing status, commit info, and controls |
| **FSM** | Finite State Machine — a computational model that transitions through defined states based on inputs |
| **tok/s** | Tokens per second — the throughput metric measuring L

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:30 AM EST.*
